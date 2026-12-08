
# AI Development Rules

## General
- Read README.md and relevant files in /docs before making changes.
- Follow the architecture defined in ARCHITECTURE.md.
- Use TypeScript with strict type checking.
- Keep integrations separated from business logic.
- Do not introduce unnecessary dependencies.

## API Integrations
- Never invent API endpoints, parameters or response fields.
- Only use official ISTOBAL and Nets/Nexi documentation.
- If documentation is missing, ask for it instead of guessing.
- Validate all API responses.
- Handle timeouts, errors and retries explicitly.
- Log API requests using correlation IDs.
- Never log card details, passwords or API secrets.
- Use sandbox/test environments before production.

## Payments
- Never store or process raw card details.
- Every payment must have a unique transaction ID.
- Prevent duplicate payments and duplicate wash starts.
- Verify payment status before requesting a wash start.
- Handle cases where payment succeeds but wash start fails.
- Never assume that a timeout means a payment failed.

## ISTOBAL
- Never send undocumented commands to a wash machine.
- Use approved Smartwash APIs where available.
- Never modify PLC or relay control without written approval.
- Verify machine status before starting a wash.

## Testing
- Write tests for every important API integration.
- Test failed requests, timeouts and duplicate requests.
- Test payment and wash-start recovery scenarios.
- Never deploy untested payment logic to production.
