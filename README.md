# The SkillSpout Current — External MCP Reference

The SkillSpout Current is SkillSpout's AI-adoption platform for member companies; this repo documents the public, member-facing MCP connector that gives your MCP-enabled AI client (e.g. Claude) programmatic access to your own account's agents, workflows, learning content, resources, and surveys.

> **Maintainers:** This repo is the source of truth for this reference going forward — please update the docs here (via PR) rather than editing the original Google Doc, so the public reference and its history stay in one place.

---

# The SkillSpout Current — External MCP Reference

**Audience:** SkillSpout members / customers using the "The SkillSpout Current" marketplace MCP connector.

**What this server is:** "The SkillSpout Current" is the public, member-facing MCP server for The Current platform. It gives you programmatic access to your own account's agents, workflows, learning content, resources, and surveys directly from an MCP-enabled AI client (e.g. Claude).

**How to connect:** Add "The SkillSpout Current" as an MCP connector in your AI client's connector/marketplace settings and complete the OAuth sign-in with your SkillSpout Current account. Once connected, the tools below become available in your session. Call `whoami` first to confirm you're connected as the right account.

**Access & permission boundaries:** Every tool on this server is scoped to **you** — all "list_my_*" and "get_my_*" tools return only data you personally own, are assigned, or (for company admins) that belongs to your company. There is no way to view another member's private data through this server. A few notes:

- `list_my_agents` and `list_my_workflows`: company admins see every agent/workflow in their company; everyone else sees only items they personally own.
- `create_my_agent` and `create_my_workflow`: you can only create records owned by you, in your own company. You cannot create on behalf of another user or company.
- `list_my_courses`, `list_my_playbooks`, `list_my_resources`, and `list_my_assigned_videos` return your personal "My Learning" set — the deduped union of direct assignments, company-wide assignments, recommendations, and pins — filtered to what your company's current AI-adoption stage makes eligible.
- `submit_my_survey` only works on assignments that are actually yours and still active (not already completed, expired, or cancelled).

## Account

### whoami

**Purpose:** Return the SkillSpout account this connection is authenticated as. **Parameters:** None. **When to use it:** First call after connecting, to confirm you're signed in as the expected account before running anything else.

## Agents

### list_my_agents

**Purpose:** List AI agents (workflows with a populated agent schematic) available to you. **Parameters:**

- `limit` (integer, optional) — Max rows to return. Default 50, max 200.
- `offset` (integer, optional) — Rows to skip. Default 0.

**Access note:** Company admins see every agent in their company; everyone else sees only agents they own. **When to use it:** To browse your agents (or, if you're a company admin, your whole company's agents) before drilling into one with `get_my_agent`.

### get_my_agent

**Purpose:** Fetch a single agent by its id. **Parameters:**

- `agent_id` (integer, required) — The agent id from `list_my_agents`.

**When to use it:** To view full detail on one agent. Returns a not_found error if the id isn't visible to you (wrong company, owned by someone else, or it's actually a plain workflow — use `get_my_workflow` for those).

### create_my_agent

**Purpose:** Create a new AI agent owned by you, in your own company. **Parameters:**

- `name` (string, required) — Agent name, minimum 3 characters.
- `agentSchematic` (object, required) — What the agent does, what it can use, and when it's done:
  - `team` (string, required) — Non-empty.
  - `specificTask` (string, required) — Non-empty.
  - `businessProblem` (string, required) — Non-empty.
  - `trigger` (string, required) — Non-empty; what starts the agent.
  - `jobs` (array, required) — At least **two** entries, each `{ description (string), isEscalation (boolean, default false) }`.
  - `dataSources` (array of strings, required) — At least one.
  - `hardConstraints` (array of strings, required) — At least one.
  - `doneCriteria` (array of strings, required) — At least one.

**When to use it:** To register a new agent idea for yourself. You are always the owner — you cannot create an agent for another company or another user. Status defaults to `draft`.

## Workflows

### list_my_workflows

**Purpose:** List workflows — process-improvement records, **not** AI agents (see `list_my_agents` for those) — available to you. **Parameters:**

- `limit` (integer, optional) — Max rows to return. Default 50, max 200.
- `offset` (integer, optional) — Rows to skip. Default 0.

**Access note:** Company admins see every workflow in their company; everyone else sees only workflows they own. **When to use it:** To browse manual-process workflows before drilling into one with `get_my_workflow`.

### get_my_workflow

**Purpose:** Fetch a single workflow by its id. **Parameters:**

- `workflow_id` (integer, required) — The workflow id from `list_my_workflows`.

**When to use it:** To view full detail on one workflow. Returns a not_found error if the id isn't visible to you, or if it's actually an agent (use `get_my_agent` for those).

### create_my_workflow

**Purpose:** Create a new manual-process workflow owned by you, in your own company. **Parameters:**

- `name` (string, required) — Minimum 3 characters.
- `description` (string, required) — What the process does manually today. Minimum 10 characters.
- `primaryCategory` (enum, required) — One of: `Customer-Facing`, `Operations`, `Finance`, `HR`, `Marketing`, `Technology`.
- `frequency` (enum, required) — One of: `multiple_daily`, `daily`, `weekly`, `monthly`, `quarterly`, `on_demand`.
- `businessValue` (enum, required) — One of: `high`, `medium`, `low`.
- `trigger` (string, required) — What starts this workflow. Non-empty.
- `avgDurationMinutes` (integer, required) — Average minutes per single run. Minimum 1.
- `subCategory` (string, optional) — Finer-grained category.
- `painPoints` (string, optional) — Current challenges with the manual process.

**When to use it:** To log a manual process you want tracked or eventually automated. Status defaults to `draft`.

## Resource Collections

### list_my_collections

**Purpose:** List the resource collections available to your company. **Parameters:** None. **When to use it:** To see what curated collections exist before opening one with `get_my_collection`.

### get_my_collection

**Purpose:** Fetch a single resource collection, including its resource list. **Parameters:**

- `collection_id` (integer, required) — The collection id from `list_my_collections`.

**When to use it:** To browse everything inside one collection. Returns a not_found error if the id isn't one of your company's collections.

## Courses

### list_my_courses

**Purpose:** List the courses assigned to you — the deduped union of your direct course assignments and your company's course assignments, filtered to courses your company's current AI-adoption stage is eligible for (the same rule the portal's My Learning page applies). **Parameters:**

- `limit` (integer, optional) — 1–100, default 50.
- `source` (enum, optional) — `all` (default), `assigned` (direct assignments only), or `company` (company-wide assignments only).

**When to use it:** To see your current learning queue before opening a course with `get_my_course`.

### get_my_course

**Purpose:** Fetch a single course assigned to you. **Parameters:**

- `course_id` (integer, required) — The `courseId` field from a `list_my_courses` row.

**When to use it:** To view one course's detail. Returns a not_found error if it's not in your assigned set.

## Playbooks

### list_my_playbooks

**Purpose:** List the playbooks on your My Learning page — derived from the courses you're assigned to or have access to, grouped by playbook, with your progress. This is the same set My Learning shows you, not the full company catalog. **Parameters:** None. **When to use it:** To see your playbook-level learning progress at a glance.

### get_my_playbook

**Purpose:** Fetch a single playbook from your My Learning set, including its course list and your progress on each. **Parameters:**

- `playbook_id` (integer, required) — The playbook id from `list_my_playbooks`.

**When to use it:** To drill into one playbook's courses and completion status. Returns a not_found error if it isn't in your My Learning set.

## Library & Knowledge-Base Resources

### list_my_resources

**Purpose:** List **all** resources assigned to you — every Library artifact type (prompt, agent, skill, template, video) and every knowledge-base resource type (document, video_recording, audio_recording, presentation, interactive, prompt) you're entitled to. This is the deduped union of your direct library assignments, your recommendations, your pins, and your knowledge-base resources. **Parameters:**

- `limit` (integer, optional) — 1–100, default 50.
- `source` (enum, optional) — `all` (default), `assigned`, `recommended`, `kb`, or `pinned`.
- `type` (enum, optional) — Filter to one resource type: `prompt`, `agent`, `skill`, `template`, `video` (Library) or `document`, `video_recording`, `audio_recording`, `presentation`, `interactive` (knowledge base — `prompt` is shared across both).

**Content shape note:** Each resource's `content` field shape depends on `resourceType` — prompts return inline text (`{type:"text", bodyText}`); agent/skill/template/video items return an external link (`{type:"link", url, platform}`); knowledge-base file-backed types return a portal view URL requiring your portal login (`{type:"portal_resource", resourceId, viewUrl, requiresPortalAuth:true}`). **When to use it:** As your one-stop list of everything assigned to you across Library and Knowledge Base.

### get_my_resource

**Purpose:** Fetch a single resource assigned to you. **Parameters:**

- `resource_id` (string, required) — The composite id from a `list_my_resources` row's `resourceId` field, e.g. `"library:123"` or `"resource:45"`.

**When to use it:** To pull one resource's full content. Returns a not_found error if the id isn't in your assigned set.

## Assigned Videos

### list_my_assigned_videos

**Purpose:** List the videos assigned to you — the deduped union of your direct library assignments, your recommendations, and your knowledge-base resources. Returns playable links (for library videos) or a portal view URL (for knowledge-base resource videos). **Parameters:**

- `limit` (integer, optional) — 1–100, default 50.
- `source` (enum, optional) — `all` (default), `assigned`, `recommended`, or `kb`.

**When to use it:** To see everything video assigned to you in one list.

### get_my_assigned_video

**Purpose:** Fetch a single video assigned to you. **Parameters:**

- `video_id` (string, required) — The composite id from `list_my_assigned_videos`, e.g. `"library:123"` or `"resource:45"`.

**When to use it:** To pull one video's playable access/link. Returns a not_found error if it isn't in your assigned set.

## Surveys

### list_my_survey_assignments

**Purpose:** List the surveys assigned to **you**, including each question set and your existing responses (if any). **Parameters:** None. **When to use it:** To find the `assignment_id` you need for `submit_my_survey`, or to review what you've already answered.

### submit_my_survey

**Purpose:** Submit responses to a survey assigned to you. **Parameters:**

- `assignment_id` (integer, required) — The survey assignment id from `list_my_survey_assignments`.
- `responses` (object or array, required) — Your answers, either as `{questionId: answer, ...}` or as an array of `{questionId (required), answer, prompt, answeredAt}`.
- `complete` (boolean, optional) — Default `true` marks the survey completed; pass `false` to save progress without completing it.

**When to use it:** To submit or save progress on an assigned survey. Rejected if the `assignment_id` isn't yours, or if the assignment is no longer active (already completed, expired, or cancelled).
