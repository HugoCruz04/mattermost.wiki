# Configurable Message Priority Labels

## The Issue

The issue can be found at [https://github.com/mattermost/mattermost/issues/35919](https://github.com/mattermost/mattermost/issues/35919).

Mattermost currently supports message priority mainly through fixed priority types such as important and urgent. This limits teams that want to classify posts using workflow-specific states like question, resolved, blocked, or other labels.

The requested improvement was to allow users/admins to personalize message priority labels so conversations can better represent open questions, resolved discussions, support states, or other team-specific message categories.

## Requirements

Web application requirements:

- Allow message priority labels to be configurable.
- Keep existing built-in behavior for `important` and `urgent`.
- Support custom labels in the post priority picker.
- Show configured labels on messages, drafts, and previews.
- Allow admins to create configurable labels.
- Allow admins to delete configurable labels.
- Do not allow deletion of system labels such as `important` and `urgent`.
- If a message references a deleted label, do not render a broken/fallback label.
- If a configured label has no custom icon, render a default priority icon.
- Expose configured labels through client config.
- Preserve persistent notification behavior for `urgent`.

## Source Code Files

Server/config:

- `server/public/model/config.go`
  - Added default `PostPriorityLabels` config.
  - Default labels include `important` and `urgent`.

- `server/config/client.go`
  - Exposes `PostPriorityLabels` to the client config.

- `server/channels/app/post_permission_utils.go`
  - Uses configured labels when validating post priority metadata.

Webapp types/selectors:

- `webapp/platform/types/src/posts.ts`
  - Defines post priority label-related types.

- `webapp/platform/types/src/config.ts`
  - Adds client config typing for `PostPriorityLabels`.

- `webapp/channels/src/packages/mattermost-redux/src/selectors/entities/posts.ts`
  - Parses configured priority labels.
  - Filters archived/invalid labels.
  - Provides fallback default labels.
  - Memoizes `getPostPriorityLabels`.

Webapp UI:

- `webapp/channels/src/components/post_priority/post_priority_picker.tsx`
  - Renders configured labels in the priority picker.
  - Adds create label behavior.
  - Adds delete label behavior for configurable labels.
  - Protects system labels from deletion.

- `webapp/channels/src/components/post_priority/post_priority_label.tsx`
  - Renders configured labels on messages.
  - Hides labels that were deleted from config.
  - Uses a default icon when configured labels do not define one.

- `webapp/channels/src/components/post_priority/post_priority_badge.tsx`
  - Renders priority badge icons using configured labels.

- `webapp/channels/src/components/post_priority/post_priority_picker.scss`
  - Adds styling for create/delete label controls.

Admin console:

- `webapp/channels/src/components/admin_console/admin_definition.tsx`
  - Adds admin setting for `ServiceSettings.PostPriorityLabels`.

i18n/tests:

- `webapp/channels/src/i18n/en.json`
  - Adds strings for configurable label UI.

- `webapp/channels/src/components/post/post_component.test.tsx`
  - Adds regression coverage for deleted labels and default icons.

## Design Of The Fix

The fix stores the priority label list as JSON in server config and exposes it to the webapp through client config. The webapp selector parses and validates that list. UI components then render labels from the selector instead of relying only on hard-coded priority values.

```mermaid
sequenceDiagram
    participant Admin
    participant Picker as PostPriorityPicker
    participant Server as Config API
    participant Store as Redux Client Config
    participant Message as PostPriorityLabel

    Admin->>Picker: Create or delete custom label
    Picker->>Server: patchConfig(PostPriorityLabels)
    Server-->>Picker: Save result
    Picker->>Store: getClientConfig()
    Store-->>Picker: Updated label list
    Message->>Store: getPostPriorityLabels()
    Message-->>Message: Render matching label
```

Deleted label behavior:

```mermaid
stateDiagram-v2
    [*] --> HasPriorityMetadata
    HasPriorityMetadata --> LabelExists: priority id found in config
    HasPriorityMetadata --> LabelDeleted: priority id missing from config
    LabelExists --> RenderLabel
    RenderLabel --> UseConfiguredIcon: icon exists
    RenderLabel --> UseDefaultIcon: icon missing
    LabelDeleted --> RenderNothing
```

## Fix Source Code

Main implementation summary:

- Added `PostPriorityLabels` server/client config support.
- Updated Redux selector to parse configured labels.
- Updated picker to render configured labels.
- Added create/delete controls for configurable labels.
- Protected `important`, `urgent`, and `system_name` labels from deletion.
- Updated message label rendering to avoid broken labels after deletion.
- Added fallback icon behavior for configured labels without icons.
- Added tests for deleted labels and default icons.

Example patch excerpt:

```diff
- const label = postPriorityLabels.find((item) => item.id === priority) || {
-     id: priority,
-     name: priority,
-     variant: 'default' as const,
-     icon: 'alert-circle-outline',
- };
+ const label = postPriorityLabels.find((item) => item.id === priority);
+ if (!label) {
+     return null;
+ }

  return (
      <Tag
          {...rest}
          variant={label.variant}
-         icon={label.icon as never}
+         icon={(label.icon || 'alert-circle-outline') as never}
```

## Submit The Fix

A pull request was submitted on the project's GitHub and can be found at [https://github.com/mattermost/mattermost/pull/36491](https://github.com/mattermost/mattermost/pull/36491).