# Organizing PHP / Windwalker Services

## Basic rules

- Services typically handle business logic and coordinate operations across database tables.
- Do not wrap simple queries (such as a one-line `findOne`); complex queries with specific rules or base query objects for further composition may be wrapped.

## Common function naming

- `get*`: returns a final result.
  - A getter with specific rules, such as `getProjectByNo(string $no, bool $forUpdate = false)`, passes `forUpdate` through `ORMOption`.
  - `getXxxOrCreate()`: wraps “create if not found” in `orm->transaction()`.
  - `getCurrentProject()` and `getProjectByTask()`: use `orm->mustFindOne()`.
- `query*`: returns a `Query` for other functions to continue composing (for example, `queryAvailableProjects(Organization $org): Query`).
- `count*`: returns a count (for example, `countAvailableProjects()` calls `query*()->count()`).
- List conditions: do not wrap only the `where` clause in `getProjects($conditions)`; encapsulate common frontend conditions such as `state` and `org_id`.
- User-visible projects: implement `getMyAvailableProjects()` with an `innerJoin` on the membership table over `queryAvailableProjects()`.
- Expired projects: implement `getExpiredProjects()` by comparing `expiry_date` with `chronos($now)`.
- Add `@return Collection<Project>` to functions that return a Collection.

### Query usage

- A Query returned by `query*` can be used directly in `foreach` or further constrained with `where` / `order`.
- If records need to be fetched and then filtered by rules, use a `Generator` (for example, `yield` inside `queryExpiredProjects()`) to create a new iterator.

## Naming and organization

Prefer splitting services by role. The naming concepts are similar to those in Vue projects; see `vue-service-organizing.md`.

| Role | Responsibility | Naming examples |
| --- | --- | --- |
| Dispatcher | Coordinates and composes actions; delegates to a Writer or Runner | `ProjectDispatcher` |
| Finder / Reader / Selector | Complex filtering, selection, and normalization for reads | `ProjectFinder`, `ProjectSelector` |
| Writer / Updater | Complex data validation and related writes | `ProjectWriter`, `ProjectUpdater` |
| Manager | Performs an action that requires both reads and writes | `TaggingManager`, `MemberManager` |
| Fetcher | Like a Finder, but reads from a remote API | `ProjectApiFetcher` |
| Runner | Asynchronous, scheduled, or time-consuming background work | `ProjectRunner`, `ProjectTaskRunner` |
| Processor | Actions, progress, and other work for a single operation | `LessonProcessor` |
| Resolver | Normalizes a query, resolves it to a corresponding item, or saves it after normalization | `ShortUrlResolver` |
| Composer / Orchestrator / Service / Facade | Combines multiple services at a higher level | `ProjectService`, `ProjectOrchestrator` |
| Handler | Handles a single event and has no direct DB relationship | `ShareHandler`, `ShortCodeHandler` |
| Validator | Data validation | `PersonalIDValidator` |
| Formatter / Parser | Data conversion or normalization | `AddressFormatter` |

- Use “verb + role” or a common noun as a suffix. Other common roles include Adapter, Creator, Accessor, Monitor, Executor, Normalizer, and Builder.
- Names based on an action noun, such as `AlertNoification` or `ProjectTagging`, are occasionally acceptable, but use them mainly when an *er role is hard to express.
- Limit generic `*Service` names to avoid god classes.
- Splitting by role can resolve circular injection: for example, `TaskComposer` can inject `ProjectFinder` and `TaskFinder`, while `ProjectWriter` does not inject `TaskComposer` in return.

## DDD directory organization

Organize directories by real-world entity (domain). Windwalker's MVC Modules already use DDD concepts.

```
src/
├── Core/
│   ├── Api/          (ApiControllerTrait.php, TokenData.php)
│   └── Auth/         (DatabaseAuthMethod.php, LdapAuthMethod.php, GoogleSocialProvider.php)
├── Features/
│   ├── Project/      (ProjectService, ProjectFinder, ProjectWriter, ProjectDispatcher)
│   └── Task/         (TaskRunner.php)
└── Shared/
    ├── Currency/     (CurrencyFormatter.php, PriceObject.php)
    ├── GitHub/       (GitHubClient.php, GitHubSdk.php)
    └── Utilities/    (TextFormatter.php)
```

- **Core**: foundational logic, Traits, and services shared across the site; the whole site would break without them. Not directly associated with an Entity (for example, Api, Auth, Cache).
- **Features**: specific to a feature or domain.
  - Most correspond directly to Entities and handle DB interactions and business logic (for example, Project, Task, User, Order, Organization).
  - Put a domain here even if it has no corresponding Entity but needs independent handling. For example, `EmailNotifyRunner` may fetch several Entities in a batch, send notifications, and save their status; Notification may include Email / SMS drivers and write to OrderHistory even if there is no `notifications` table.
- **Shared**: stateless functionality or miscellaneous utilities that do not belong to a specific domain and can be used anywhere (for example, Currency, GitHub, DateTime, HTML, Utilities).
  - These affect only a few pages and do not break every page when unavailable. For example, a Slack helper that only has `send()` and does not write information back.
- Do not put all existing Services under Features; split them across the three directories.
- About 80% of Services correspond to Entities and most belong in Features; not every item in Features must correspond to an Entity.

## Existing Windwalker directories (do not move)

Keep these in place because of autogenerated code:

- Component, Cache, Middleware, Entity, Repository, Field, Data, Job

## Original sources

(Use Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/PADWi>
