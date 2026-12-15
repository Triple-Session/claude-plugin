# Triple Session for Claude

![Triple Session](.claude-plugin/icon.png)

Triple Session evaluates sales and customer meetings against your scorecards and turns them into coaching. This plugin connects Claude to your Triple Session account so you can ask about meetings, scores, roleplays, training and CRM deals in plain language.

## What you can ask

- "What objections came up in last week's discovery meetings, and how were they handled?"
- "Prepare me for my next meeting on the Acme deal."
- "Find the moment where the customer asked about pricing and quote it."
- "Which Academy courses would help with objection handling?"

## Requirements

- A Triple Session account. Ask your Triple Session admin if you don't have one.
- The first time Claude uses a tool, it opens a Triple Session page where you sign in and approve the connection.

## What the plugin does

The plugin adds one remote MCP server, `https://app.triplesession.com/api/mcp/directory`, and nothing else. It runs no local commands, hooks or scripts.

- **Read-only.** Every tool reads data; none creates, changes or deletes anything.
- **Same access as the app.** Claude sees only what you can open in Triple Session. Admins see the company, managers see their managed teams, members see their own meetings and those their workspace shares. Private meetings stay visible only to their owner and the people they were shared with.
- **Sign-in with OAuth 2.1.** You approve the connection on a Triple Session page. Tokens carry only the scopes your role allows.
- **Data sent.** The plugin sends tool requests, such as search text and record IDs, only to Triple Session. Triple Session logs each tool call for security and support and keeps that log for 90 days.

## How people in recorded meetings are told

Triple Session's recorder joins live Zoom, Google Meet and Microsoft Teams meetings as a visible participant named "[Company name]'s Notetaker", and the meeting platform shows its own recording notice to everyone in the call. Phone calls from dialers and uploaded files are recorded by the customer's own systems; Triple Session only receives the recording. Customers agree in Triple Session's terms to tell the people they record and to get their consent where the law requires it.

## Tools

| Area | Tools |
| --- | --- |
| Meetings | `search_calls`, `list_calls`, `get_call`, `get_call_transcript`, `search_transcript_segments`, `search_conversations`, `search_keyword_totals`, `get_call_deal_insights` |
| Roleplays | `search_roleplay_calls`, `search_roleplay_conversations`, `list_roleplay_personas` |
| Scorecards and coaching | `list_scorecards`, `get_scorecard_rubric`, `get_my_profile`, `team_members`, `list_managed_workspaces` |
| CRM deals | `list_deals`, `list_my_deals`, `get_deal`, `get_deal_properties`, `list_deal_meetings`, `list_deal_emails`, `list_deal_notes`, `list_my_recent_crm_emails` |
| Training | `search_academy_content` |
| Account | `get_my_permissions` |

`team_members` and `list_managed_workspaces` are available to admins and managers only.

## Links

- Documentation: https://docs.triplesession.com/mcp-server
- Privacy policy: https://www.triplesession.com/privacy-policy
- Terms of service: https://www.triplesession.com/terms-of-service
- Support: support@triplesession.com
