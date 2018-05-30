#### Overview of the application's endpoints:
##### All endpoints extend from `/api/v1/`
- [account](#account)
- [authentication](#authenticate)
- [resources](#resources)
- [jobs](#jobs)

***

### account
| Method | endpoint | parameters | Requires Token |
|--------|----------|------------|----------------|
| POST   | `/`      | `{firstname, lastname, email, password}` | No |
| PUT    | `/`      | Not Implemented | Yes |
| DELETE | `/`      | `{}` |Yes |

### authenticate
| Method | endpoint | parameters | Requires Token |
|--------|----------|------------|----------------|
| POST   | `/login` | `{email, password}` | No    |
| POST   | `/logout`| `{}`       | Yes            |


