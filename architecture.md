# Architecture Rules

Favor clean architecture and separation of concerns.

Frontend:
- UI components should remain thin.
- Business logic belongs in services or utilities.
- Shared logic should live in reusable modules.

Backend:
- Controllers should remain thin.
- Business logic belongs in services.
- Data access belongs in repositories.

Avoid:
- giant files
- circular dependencies
- hidden coupling
- duplicated logic