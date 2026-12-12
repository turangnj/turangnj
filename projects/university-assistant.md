# University Assistant

This prototype brings university information into an Azerbaijani-language chat interface. It covers common questions and admissions topics and includes a voice-input route.

## Implementation

The browser interface calls PHP endpoints for chat and voice. Admissions lookups, general search and model integration live in separate modules, so structured university information can be maintained independently of the conversational layer.

An admissions question is a good example of this split. The browser handles the conversation, and the PHP layer can use structured admissions information to answer a question about a specific program. The same interface accepts typed questions and audio.

This portfolio entry documents the application structure and user workflow. Operational data, internal configuration and voice samples are excluded.

**Stack** · PHP, JavaScript, HTML, CSS
