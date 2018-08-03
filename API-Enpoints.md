#### Overview of the application's endpoints:

- [account](#Account)
- [authentication](#Authenticate)
- [resources](#Resources)
- [jobs](#Jobs)

##### All endpoints extend from `/api/v1`

##### All Responses, at the very least, contain the following information:

| Field          | Description                                                   |
|----------------|---------------------------------------------------------------|
| success        | Boolean value stating whether the operation completed.        |
| error          | Null if success is true; otherwise the error generated.       |
| message        | Human friendly text describing the interaction with the API.  |

###### The following endpoints are laid out in the following format:
| Column Header  | Description                                                   |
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

### Resources (`/resources`)
| method | endpoint | parameters | requires token |
|--------|----------|------------|----------------|
| GET    | `/`      | `{}`       | Yes            |
| POST   | `/`      | `{ip_address, ram, cores, cpus, gpus, status, price, owner, createdBy, updatedBy, machine_name}`| Yes |
| PUT    | `NOT IMPLEMENTED`| `{}` | Yes          |
| DELETE | `/`      | `{resource_id}` | Yes        |

### Jobs (`/jobs`)
| method | endpoint    | parameters | requires token | Description                             |
|--------|-------------|------------|----------------|-----------------------------------------|
| GET    | `/`         | `{}`       | Yes            | Gets all the jobs for the current user. |
| GET    | `/{job_id}` | `{}`       | Yes            | Gets job <job_id> for the current user. |
| POST   | `/`         | `{workers, 
                           cores, 
                           memory, 
                           timeslot_id, 
                           price, source_files, input_files}` | Yes | Adds a job to be run. | 
| PUT    | `/{job_id}` | `{}`       | Yes            | NOT IMPLEMENTED                         |
| DELETE | `/{job_id}` | `{}`       | Yes            | Deletes job with <job_id>               |
