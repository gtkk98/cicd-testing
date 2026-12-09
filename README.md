# CI/CD Testing Demo
![CI/CD Pipeline](http://github.com/${{ github.repository }}/workflows/CI/CD%20Pipeline/badge.svg)
Demostration of automated testing and building with Github Actions.
## Features
- Automated testing on every commit
- Code coverage reporting
- Matrix builds across Node versions
- Production-ready build artifacts
## Running Locally
```bash
npm install
npm test
npm start
```
## CI/CD
This project uses Github Actions for:
- Running test suite on every push/PR
- Generating code coverage reports
- Building production bundles
- Testing across multiple Node.js versions
