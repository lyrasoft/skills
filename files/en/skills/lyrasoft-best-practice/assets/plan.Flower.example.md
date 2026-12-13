# Flower MVC Work Plan

- $stage: `Admin`
- $subject: `Flower`

## Goal

<!-- agent: Briefly describe the problem this feature solves -->

## References

<!-- agent: Describe the documents the agent should read before generating the MVC; paths must start from the project root -->

- [Windwalker MVC Architecture](https://windwalker.io/documentation/unicorn/mvc-crud/mvc-concepts.md)
- `.agents/skills/windwalker/references/development-app/mvc-generation.md` MVC generation guide

## Table (`flowers`)

<!-- agent: For YAML format, copy directly from <https://raw.githubusercontent.com/windwalker-io/unicorn/refs/heads/main/resources/tmpl/schema.yml> -->
<!-- agent: If the Entity and migrations do not exist yet, plan the fields here. If they already exist, copy their definitions here -->

```yaml
# Entity: Flower
flower:
    # ...

# agents: Plan related tables according to the task requirements; each must still have an Entity, not just a plain-text table name

# Entity: FlowerLocation
flower_locations:
    # ...
```

## Form Fields

<!-- agent: Use lists and a structured format as much as possible so the user can edit -->
<!-- agent: Field instructions are usually expressed as Field class names; a non-existent Field may need to be customized. Ask the user when it cannot be decided or the scope is too large -->

List only the manually specified ones; other fields are generated automatically by the generator.

- type: `ListField` -> FlowerType enum
- prefix: `FlowerPrefixField`
- details: `RepeatableField`, allows adding multiple `FlowerDetail` items, each `FlowerDetail` has:
  - title: `TextField`
  - description: `TextareaField`
  - date: `CalendarField`

<!-- agent: Generate the following sections as needed -->

## Execution Steps

<!-- agent: These steps must also be generated from the actual plan and documentation recommendations, so the user can decide how far to execute at a time -->

1. Create migration and Entity
2. Run the generator
3. Adjust Form / View
4. Implement Services and other logic
5. Test
