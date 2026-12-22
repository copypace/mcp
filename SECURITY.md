# Security Policy

## Privacy & Zero-Knowledge Guarantees
- **Zero-Knowledge Vault isolation:** Clips saved in CopyPace's end-to-end encrypted Zero-Knowledge Vault (`is_secret: true`) are **never** decrypted or exposed through the MCP server.
- **OAuth 2.1 + PKCE & Scoped API Keys:** Remote MCP sessions authenticate via OAuth 2.1 (`S256` PKCE, Dynamic Client Registration) or revocable scoped API keys (`clips:read`, `clips:write`, `boards:read`, `boards:write`).
- **Sandboxed HTML previews:** Shared HTML websites, menus, and UI component snips are sanitized server-side and rendered inside strict `<iframe sandbox="">` containers with scripts disabled.

## Reporting a Vulnerability
Please report security issues privately to **support@copypace.com** or via https://copypace.com/security. We respond promptly and never ask you to disclose vulnerabilities publicly before a fix is deployed.
