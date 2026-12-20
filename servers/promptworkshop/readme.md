# PromptWorkshop MCP Server

Turn rough coding tasks into scoped, testable prompts with constraints, failure handling, and acceptance checks before your coding agent writes code.

## Connection

- Transport: `streamable-http`
- Endpoint: `https://www.promptworkshop.io/api/mcp/v1`
- Authentication: OAuth 2.1 with dynamic client registration (PKCE S256). No static secrets required.

## Available Tool Groups

Tools are discovered dynamically at runtime (`dynamic.tools: true`):

- **Task hardening**: `promptworkshop_clarify`, `promptworkshop_optimize_start`, `promptworkshop_optimize_wait`, `promptworkshop_optimize_status`, `promptworkshop_optimize_cancel`, `promptworkshop_optimize_estimate`, `promptworkshop_optimize`
- **Saved builds and prompts**: `promptworkshop_list_packages`, `promptworkshop_list_repo_packages`, `promptworkshop_list_presets`, `promptworkshop_list_starred_prompts`
- **Result Audit**: `promptworkshop_result_audit_start`, `promptworkshop_result_audit_wait`, `promptworkshop_result_audit_status`, `promptworkshop_result_audit_cancel`, `promptworkshop_result_audit_adopt`
- **Preferences**: `promptworkshop_get_suggestion_preference`, `promptworkshop_set_suggestion_preference`

## Requirements

- A PromptWorkshop account with API access at https://www.promptworkshop.io.
- PromptWorkshop prepares and reviews instructions; it does not run your code, edit your repository, or execute tests.

## Links

- Website: https://www.promptworkshop.io
- Connector documentation: https://www.promptworkshop.io/developers/connector
- Privacy policy: https://www.promptworkshop.io/privacy
- Terms of service: https://www.promptworkshop.io/terms
- Support: https://www.promptworkshop.io/contact (info@promptworkshop.io)
