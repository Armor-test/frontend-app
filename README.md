# Frontend App

React frontend with intentionally vulnerable dependencies for Harness CI security scanning demo.

## Vulnerable Dependencies
- `axios@0.21.1` - SSRF vulnerability
- `lodash@4.17.19` - Prototype pollution
- `node-forge@0.10.0` - Multiple CVEs
- `serialize-javascript@3.1.0` - XSS via crafted input
- `elliptic@6.5.3` - Timing attack
- `postcss@7.0.35` - ReDoS
- `minimist@1.2.5` - Prototype pollution

## Docker
```bash
docker build -t frontend-app .
```
