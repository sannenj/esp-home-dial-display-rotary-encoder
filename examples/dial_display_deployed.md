The deployed-device snapshot also dims on inactivity and enters deep sleep after its configured timeout. Its dim and sleep timeouts are adjustable in Home Assistant and persisted to flash; defaults are 15 seconds and 30 minutes. Touch is the only wake source. Knob and button inputs are unavailable during deep sleep; button wake is omitted because the button uses ESP32-S3 strapping pin GPIO0.

The deployed snapshot reports its display mode and active page to Home Assistant. The `Dial Page` select can switch among the Audio, Lights, Source, TV, Ventilation, and clock pages while the dial is awake.

The dial starts on the digital clock. After the configurable clock timeout (default 60 seconds of inactivity), it returns there automatically; a knob press returns to the previous page without triggering that page's click action. The previous page is remembered across deep sleep until a knob press or manual page change. The clock timeout is persisted and automatically kept strictly between the dim and sleep timeouts. Page order is TV, Source, Audio, Digital Clock, Lights, Ventilation, Analog Clock.

On the Ventilation page, turn the knob to select CNT1, CNT2 or CNT3 via `select.home_ducobox_ventilation_state`. Its green, three-segment arc and percentage show the target flow reported by the `percentage` attribute of `fan.ducobox_2`, rather than assuming a flow for the selected mode.

The TV page uses the same volume source and target as the Audio page, `media_player.huiskamer`. A tap or knob click toggles play/pause on `media_player.tv_streamer`, and horizontal swipes change tracks. The page reuses the volume dial and playback indicator.
