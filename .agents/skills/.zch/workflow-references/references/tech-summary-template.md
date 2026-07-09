```yaml
tech_summary:
  feature: "<feature-slug>"
  prd_path: "/docs/references/<feature-slug>/prd.md"
  ux_path: "/docs/references/<feature-slug>/ux.md"

  touched_paths:
    - "src/api"          # 根据实际项目结构填写
    - "src/frontend"

  apis:
    - id: "TECH-API-1"
      method: "GET"
      path: "/api/items"
      complexity: "low"   # low|medium|high
      traces_to: ["FR-1"]

  entities:
    - id: "TECH-MODEL-1"
      name: "Item"
      table: "items"
      traces_to: ["FR-1"]

  migrations:
    - id: "MIG-1"
      kind: "create_table"  # create_table|alter_table|data_backfill|other
      rollback: "DROP TABLE items;"
      blocks: ["TECH-MODEL-1"]

  external_dependencies: []  # e.g. ["PostgreSQL", "Redis", "S3"]
  env: ["DATABASE_URL"]

  test_commands:             # 从 docs/TEST.md 读取（如不存在，参考 AGENTS.md）
    - "{typecheck}"
    - "{lint}"
    - "{test_runner}"
```
