# Part B: API Reference Entry
**Endpoint:** Create a New Task

## `POST /api/v1/projects/{projectId}/tasks`

Creates a new task inside a specified project and assigns it to a team member. Only authenticated users who are members of the target project can create tasks within it.

---

### Request Headers

| Header | Value | Required | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | `Bearer <access_token>` | Required | A valid JSON Web Token (JWT) identifying the authenticated user making the request. |
| `Content-Type` | `application/json` | Required | Tells the server that the request payload is formatted as JSON. |
| `Accept` | `application/json` | Optional | Specifies that the client expects a JSON-formatted response. |

---

### Request Parameters

#### Path Parameters

| Parameter | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `projectId` | `string` | Required | The unique identifier of the project where the task will be created (e.g., `proj_98a72b`). |

#### Query Parameters
*This endpoint does not accept any query parameters.*

#### Request Body Parameters

| Field | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | Required | A short, descriptive name for the task (1–150 characters). |
| `description` | `string` | Optional | Detailed instructions, acceptance criteria, or context for the task. Defaults to `null` if omitted. |
| `assigneeId` | `string` | Required | The unique user ID of the team member responsible for completing the task (e.g., `usr_44109`). |
| `dueDate` | `string` | Required | The target completion date and time formatted in ISO 8601 UTC format (`YYYY-MM-DDTHH:MM:SSZ`). |
| `priority` | `string` | Required | The urgency level of the task. Must be one of three allowed values: `"low"`, `"medium"`, or `"high"`. |

---

### Example Request

```http
POST /api/v1/projects/proj_98a72b/tasks HTTP/1.1
Host: ://taskflowapp.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.sampletoken
Content-Type: application/json
```

```json
{
  "title": "Design database schema for user authentication",
  "description": "Create ERD diagrams and SQL migration scripts for users, roles, and password reset tokens.",
  "assigneeId": "usr_44109",
  "dueDate": "2026-12-15T17:00:00Z",
  "priority": "high"
}
```

---

### HTTP Response Codes

| Status Code | Status Text | When It Occurs |
| :--- | :--- | :--- |
| **`201`** | `Created` | The task was successfully validated, saved to the project, and returned in the response body. |
| **`400`** | `Bad Request` | The request JSON is malformed, a required field is missing, `dueDate` is not in ISO 8601 format, or `priority` is not `"low"`, `"medium"`, or `"high"`. |
| **`401`** | `Unauthorized` | The `Authorization` header is missing, improperly formatted, or contains an expired/invalid access token. |
| **`403`** | `Forbidden` | The authenticated user does not have permission to create tasks in this project, or the `assigneeId` does not belong to the project workspace. |
| **`404`** | `Not Found` | No project exists matching the provided `projectId` in the URL path. |
| **`500`** | `Internal Server Error` | An unexpected server-side error occurred while saving the task. |

---

### Example Successful Response (`201 Created`)

```json
{
  "id": "tsk_77310f",
  "projectId": "proj_98a72b",
  "title": "Design database schema for user authentication",
  "description": "Create ERD diagrams and SQL migration scripts for users, roles, and password reset tokens.",
  "status": "todo",
  "priority": "high",
  "assignee": {
    "id": "usr_44109",
    "name": "Amina Ochieng",
    "email": "amina.ochieng@example.com"
  },
  "createdBy": "usr_10294",
  "dueDate": "2026-12-15T17:00:00Z",
  "createdAt": "2026-12-03T10:55:00Z",
  "updatedAt": "2026-12-03T10:55:00Z"
}
```
