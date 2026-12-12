# Lab4-2024130117

Lab4 DevOps practice (HIT 开源软件开发实践).

- Maven + JUnit 4 project
- GitHub Actions runs `mvn test` on every push (`.github/workflows/action-demo.yml`)
- Jenkins polls the `dev` branch, runs `mvn validate` / `mvn test`, then opens a PR to `main`
