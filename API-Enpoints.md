#### Overview of the application's endpoints:

- [account](#account)
- [authentication](#authenticate)
- [resources](#resources)
- [jobs](#jobs)

##### All endpoints extend from `/api/v1`
| Field          | Description                                                   |
|----------------|---------------------------------------------------------------|
| Method         | The HTTP method by which to interact with the endpoint.       |
| endpoint       | The endpoint to interact with.                                |
| parameters     | The request body sent to the server.                          |
| requires token | The endpoint requires a jwt token for successful interaction. |
***

### Account (`/account`)
| method | endpoint | parameters | requires token |
|--------|----------|------------|----------------|
| POST   | `/`      | `{firstname, lastname, email, password}` | No |
| PUT    | `/`      | Not Implemented | Yes |
| DELETE | `/`      | `{}` |Yes |

### Authenticate (`/auth`)
| method | endpoint | parameters | requires token |
|--------|----------|------------|----------------|
| POST   | `/login` | `{email, password}` | No    |
| POST   | `/logout`| `{}`       | Yes            |


