# Ability to Send a Timer in Chat Messages

## The Issue

The issue can be found at [https://github.com/mattermost/mattermost/issues/35625](https://github.com/mattermost/mattermost/issues/35625). It is a feature request to add the ability for users to send a timer inside chat messages that counts down and notifies participants when the time expires. Currently, users who need to coordinate short tasks, reminders, or waiting periods (e.g., "wait 5 minutes", "meeting starts in 10 minutes") must rely on external timers or manual reminders, which breaks the chat workflow. The request proposes a built-in timer that counts down visually and notifies participants when the time expires.


## Requirements

The issue describes the following requirements:

- Users should be able to send a timer directly in the chat using a simple command, for example: `/timer 5m`, `/timer 10m Deploy starts`, `/timer 30s`.

- The message should display a countdown timer in the chat that updates visually (e.g., `05:00` → `04:59` → …).

- When the timer reaches zero, a notification should be sent in the thread or channel, with an optional sound or highlight.

- The timer should appear as a formatted message block. Hovering shows remaining time.

- The feature should help teams coordinate time-sensitive actions, improving productivity without leaving the chat. Useful for standups, deployments, breaks, and quick reminders.


## Source Code Files

The source files created or modified for this issue were:

- **Server-side (Go)**

  - **command_timer.go** — New file. Implements the `TimerProvider` struct with `GetTrigger()`, `GetCommand()`, and `DoCommand()` methods. Parses the duration and optional message, creates a `custom_timer` post, and spawns a goroutine to send a notification when the timer expires.

  - **command_timer_test.go** — New file. Unit tests covering empty arguments, invalid duration format, zero duration, valid timer creation, and cancelled (deleted) timer behavior.

  - **en.json** — Modified. Adds 8 new i18n translation entries for the timer command: `api.command_timer.name`, `.desc`, `.hint`, `.empty`, `.invalid_format`, `.invalid_duration`, `.create_failed`, `.expired`, and `.expired_no_message`.

- **Client-side (React / TypeScript)**

  - **timer_message.tsx** — New file. A `TimerMessage` React component that reads the `expire_at` prop from the post, runs a `setInterval` countdown, and renders a styled badge showing the remaining time or an "expired" state.

  - **timer_message.scss** — New file. Styles for the `TimerMessage` component: inline-flex badge with themed colors (`--button-bg`, `--button-color`), tabular-nums for the countdown digits, and an `.expired` state using `--error-text`.

  - **timer_message.test.tsx** — New file. Unit tests for the `TimerMessage` component covering: active countdown rendering, expired state, missing `expire_at` prop, deleted post, and RHS styling.

  - **post_markdown.tsx** — Modified. Imports `TimerMessage` and conditionally wraps `custom_timer` posts in a container that shows the countdown badge alongside the markdown content.

  - **constants.tsx** — Modified. Adds `CUSTOM_TIMER: 'custom_timer'` to the `PostTypes` object.


## Design of the Fix

The `/timer` feature spans both the server and the client. On the server side, the slash command handler parses the user input, validates the duration (1s–4h range), creates a `custom_timer` post with an `expire_at` property, and spawns a background goroutine. This goroutine uses `time.Sleep` to wait the specified duration, then checks whether the post was deleted (supporting cancellation). If the post still exists, it creates a notification post via the System Bot. On the client side, a `TimerMessage` React component reads the `expire_at` timestamp from the post's properties and runs a `setInterval`-based countdown that re-renders every second, displaying the remaining time as a styled badge.

The following UML sequence diagram illustrates the flow from command input through the timer goroutine to the expiration notification:

<img width="1153" height="657" alt="image" src="https://github.com/user-attachments/assets/0dae87a0-7076-4b2d-920f-b3777419eed4" />

The following UML state diagram represents the lifecycle of a timer from the server's perspective:

<img width="507" height="836" alt="image" src="https://github.com/user-attachments/assets/3289c87e-3a6d-4da1-a2a0-bf90d345df34" />


## Fix Source Code

The fix is organized into two main components: the server-side slash command handler and the client-side countdown component.

### Server: `command_timer.go`

The `TimerProvider` struct implements the `CommandProvider` interface. The `DoCommand` method handles the full lifecycle:

```go
func (timer *TimerProvider) DoCommand(a *app.App, rctx request.CTX,
    args *model.CommandArgs, message string) *model.CommandResponse {

    parts := strings.SplitN(message, " ", 2)
    if len(parts) == 0 || parts[0] == "" {
        return &model.CommandResponse{
            Text:         args.T("api.command_timer.empty"),
            ResponseType: model.CommandResponseTypeEphemeral,
        }
    }

    durationStr := parts[0]
    duration, err := time.ParseDuration(durationStr)
    const maxTimerDuration = 4 * time.Hour
    if err != nil {
        return &model.CommandResponse{
            Text:         args.T("api.command_timer.invalid_format"),
            ResponseType: model.CommandResponseTypeEphemeral,
        }
    }
    if duration <= 0 || duration > maxTimerDuration {
        return &model.CommandResponse{
            Text:         args.T("api.command_timer.invalid_duration"),
            ResponseType: model.CommandResponseTypeEphemeral,
        }
    }
    // (...)
}
```

The method parses the first word as a Go duration (e.g., `5m`, `30s`, `1h`) and treats the rest as an optional message. It validates the duration is between 1 second and 4 hours, returning ephemeral error messages for invalid input.

After validation, it creates a `custom_timer` post with the expiration timestamp stored in the `expire_at` prop, and spawns a background goroutine:

```go
a.Srv().Go(func() {
    time.Sleep(duration)

    post, storeErr := a.Srv().Store().Post().GetSingle(rctx, createdPost.Id, true)
    if storeErr != nil || post.DeleteAt > 0 {
        return // Timer was cancelled (post deleted)
    }
    // (...)
    notifyPost := &model.Post{
        ChannelId: args.ChannelId,
        RootId:    args.RootId,
        UserId:    systemBot.UserId,
        Message:   replyMsg,
    }
    a.CreatePostMissingChannel(rctx, notifyPost, true, true)
})
```

The goroutine sleeps for the specified duration, then checks whether the post still exists. If the user deleted the timer post, the goroutine silently returns. Otherwise, it creates a notification post from the System Bot mentioning the user.

### Client: `timer_message.tsx`

The `TimerMessage` component uses `useState` and `useEffect` to manage a real-time countdown:

```tsx
export const TimerMessage = ({ post, isRHS }: Props) => {
    const targetTimestamp = post.props?.expire_at as number | undefined;
    const [timeLeft, setTimeLeft] = useState<number>(() => {
        if (!targetTimestamp) return 0;
        return Math.max(0, targetTimestamp - Date.now());
    });

    useEffect(() => {
        if (!targetTimestamp) return undefined;
        const updateTimer = () => {
            setTimeLeft(Math.max(0, targetTimestamp - Date.now()));
        };
        updateTimer();
        const interval = setInterval(updateTimer, 1000);
        return () => clearInterval(interval);
    }, [targetTimestamp]);
    // (...)
};
```

The component reads `expire_at` from the post props, calculates the difference from `Date.now()`, and updates every second. It formats the remaining time as `HH:MM:SS` or `MM:SS` and renders a styled badge that transitions to an "expired" state when the timer reaches zero.


## Submit the Fix

A pull request was submitted on the project's GitHub and can be found at [https://github.com/mattermost/mattermost/pull/35839](https://github.com/mattermost/mattermost/pull/35839).
