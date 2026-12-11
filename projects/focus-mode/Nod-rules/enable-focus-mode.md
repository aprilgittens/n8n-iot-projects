When I tell you to start or turn on focus mode, extract the duration from what I say and execute my n8n workflow named "Focus Mode".

For example, if I say, "Start focus mode for 1 hour," interpret the duration in minutes as duration_minutes: 60

Confirm the request and duration and then execute the workflow. If I don't specify a duration, ask me how long focus mode should be enabled.

Pass the duration_minutes value to the "Focus Mode" workflow. The workflow will calculate the start and end times and will create a Focus Session.

Only trigger this workflow when I explicitly request to turn on focus mode, not when I'm discussing 'focus mode' as a concept.