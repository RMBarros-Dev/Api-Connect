# Changelog

Registro as alterações relevantes do laboratório de APIs.

## [Unreleased]

### Engineering governance
- Documented proposed branch rules and release policy; explicit dependency audit gate.
- Changed weekly metrics automation to propose a manual-review PR instead of pushing to the default branch.
- Added isolated live API and idempotence validation for metrics.
- Updated Aspire and MessagePack; removed nodemon in favor of native Node watch; verified API tests and restart.


### Added
- Workflow de CI para testes HTTP e build das soluções Node.js/.NET.
- Testes automatizados para health check e ciclo CRUD da API Express.
- Dependabot, CodeQL, política de segurança e governança de contribuição.
- Documentação arquitetural com distinção explícita entre as duas implementações.
