# Do Not Disturb Schedule in Notification Preferences

**The Issue**  
Issue reference: [`GH-35225`](https://github.com/mattermost/mattermost/issues/35225).  
Users currently have static notification preferences and ad-hoc status controls, but no dedicated schedule inside **User Settings → Notifications** to control when notifications should be silenced automatically. This creates a workflow gap: users must repeatedly change status manually or use separate UI paths, which is error-prone and inconsistent with personal working hours.  

The proposed built-in solution introduces a **Do not disturb schedule** section in notification settings with configurable time boundaries and weekend behavior, persists those preferences in `notify_props`, and applies timed DND logic based on schedule evaluation.

**Requirements**  
- Add a dedicated **Do not disturb schedule** section in Notification Settings.
- Provide controls:
  - Enable/disable schedule.
  - Start time (`from`).
  - End time (`to`).
  - Weekend override (`allow notifications on weekends`).
- Persist schedule preferences in user `notify_props`.
- On activation, evaluate schedule and set timed DND when the current time is outside the allowed notification window.
- Weekend behavior must support both cases:
  - Weekend notifications allowed.
  - Weekend notifications not allowed.
- Include automated tests for:
  - Notifications when schedule is deactivated.
  - Silence when activated and outside schedule.
  - Notifications when activated and inside schedule.
  - Both weekend modes.
- Maintain consistent settings UX with Save/Cancel behavior and existing settings section architecture.

**Source Code Files**  
* **Server-side (N/A)**
    * No server-side files were modified for this feature. Logic is implemented on the client and persisted through existing user update APIs.

* **Client-side (TypeScript/React + Jest)**
    * `webapp/channels/src/components/user_settings/notifications/index.ts` — **Modified**. Added `setStatus` to `mapDispatchToProps` so the settings component can trigger timed DND status updates.
    * `webapp/channels/src/components/user_settings/notifications/user_settings_notifications.tsx` — **Modified**. Added DND schedule UI section, persisted preference keys, schedule decision helpers, and timed DND application logic.
    * `webapp/channels/src/components/user_settings/notifications/user_settings_notifications.test.tsx` — **Modified**. Added unit tests for schedule and weekend behavior; updated component test props to include `setStatus`.
    * `webapp/channels/src/components/user_settings/notifications/__snapshots__/user_settings_notifications.test.tsx.snap` — **Modified**. Updated snapshots to reflect the new DND schedule section in the notification settings UI.

**Design of the Fix**  
The fix follows a client-centric architecture that extends the existing notification settings panel. The UI captures schedule preferences and stores them in `notify_props` using dedicated keys. Schedule decisions are encapsulated in pure helper functions (`parseMinutesFromTimeValue`, `isTimeInsideScheduleWindow`, `shouldSilenceForDndSchedule`) to make behavior deterministic and testable. When schedule activation is toggled, the component evaluates current time/weekend rules and, if required, dispatches `setStatus` with `status: DND` and a computed `dnd_end_time`. Persistence uses existing `updateMe/patchUser` flows, avoiding any new server contracts.

<img width="1020" height="560" alt="TLF1Rjim3BthAmYVuY6Txm4sj9WthDZM3VDoAs2e4kC8KIJ1f9i6m_vzjEoiDOfTB81yUk_nKRucrZqFHw-quTZ3bh1NIKhEkAG3Gt4NsUsSqUnYW0QPNUW8jhVtOJK8kAMvr8ONG7hBz5GMe4VaagynUxI3HwZHE1f9FwDFs9CGqZuEtZREOp3uAVPri1VuHFOrTiui-NvA-mbkp2Xx7yHDmve7ol2fkiIF4yBDZ-m_MStu" src="https://github.com/user-attachments/assets/bf152f95-9c5e-4565-8ebd-1b482a5b3da1" />

<img width="693" height="902" alt="XLBDJiCm3BxdANoQ168lm05jeZjmMIK6sc7Y41gFMMJErBWh4-BTIT9MQhl1Zlxy_TXEPbvqATNUgitj6qod3x0gTcWgYnbv_MxHA3L61hG5DzWzl7ei0LFfmRTjDUPTYkZ4fgbxQXN64pmB-rO0tRoBexPL83qw5loIq1aXYRL6_4GsSsjTdGBh1e3917G4bqveIuKMSknpRld-7pkZJtdPyfxHIqc596idEonhyc5y60T7" src="https://github.com/user-attachments/assets/f89e257d-4cc8-4116-a035-7a66cc1554fd" />



**Fix Source Code**  
The implementation is split across UI wiring, persistence, decision logic, and tests.

1. **Preference persistence and wiring (Client)**
   - Added schedule keys:
     - `dnd_schedule_enabled`
     - `dnd_schedule_from_time`
     - `dnd_schedule_to_time`
     - `dnd_schedule_allow_weekends`
   - These keys are loaded in `getDefaultStateFromProps(...)` and saved in `handleSubmit(...)`.
   - This ensures schedule values survive modal close/reopen and user session changes.

2. **Deterministic schedule decision logic (Client)**
   - Introduced pure helpers:
     - `parseMinutesFromTimeValue(...)`
     - `isTimeInsideScheduleWindow(...)`
     - `shouldSilenceForDndSchedule(...)`
   - Key behavioral rule:
     - If schedule disabled → do not silence.
     - If weekend and weekend notifications are allowed → do not silence.
     - Otherwise, silence only when outside notification window.
   - This isolates business logic from React lifecycle/event code and makes edge-case testing straightforward.

3. **Timed DND application (Client)**
   - On schedule enable toggle, component calls `applyTimedDndFromSchedule()`.
   - If silencing is required, dispatches:
     - `setStatus({ status: DND, dnd_end_time, manual, last_activity_at })`
   - End time is computed for the next schedule boundary to avoid indefinite DND.

4. **Test coverage (Client)**
   - Added tests for the exact scenarios requested:
     - deactivated → notify
     - activated + outside window → silence
     - activated + inside window → notify
     - weekend allowed → notify
     - weekend not allowed + outside window → silence
   - Snapshot updates confirm UI section integration and rendering stability.

**Submit the Fix**  
A pull request was submitted on the project's GitHub and can be found at https://github.com/mattermost/mattermost/pull/36209.
