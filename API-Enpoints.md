#### Overview of the application's endpoints:

- [account](#account)
- [authentication](#authenticate)
- [resources](#resources)
- [jobs](#jobs)

***

##### All endpoints extend from `/api/v1/`

***

### Account (`/account`)
| Method | endpoint | parameters | Requires Token |
|--------|----------|------------|----------------|
| POST   | `/`      | `{firstname, lastname, email, password}` | No |
| PUT    | `/`      | Not Implemented | Yes |
| DELETE | `/`      | `{}` |Yes |

### Authenticate (`/auth`)
| Method | endpoint | parameters | Requires Token |
|--------|----------|------------|----------------|
| POST   | `/login` | `{email, password}` | No    |
| POST   | `/logout`| `{}`       | Yes            |


