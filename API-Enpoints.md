#### Overview of the application's endpoints:

- [account](#account-account)
- [authentication](#authenticate-auth)
- [resources](#resources-resources)
- [jobs](#jobs-jobs)
- [pricing](#pricing-pricing)

**_All endpoints extend from `/api/v1`_**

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
| POST   | `/account/`      | `{firstname, lastname, email, password}` | No  |
| PUT    | `/account/`      | Not Implemented                          | Yes |
| DELETE | `/account/`      | `{}`                                     |Yes |

### Authenticate (`/auth`)
| method | endpoint | parameters | requires token |
|--------|----------|------------|----------------|
| POST   | `/auth/login` | `{email, password}` | No  |
| POST   | `/auth/logout`| `{}`                | Yes |

### Resources (`/resources`)
| method | endpoint | parameters | requires token | Description                                  |
|--------|----------|------------|----------------|----------------------------------------------|
| GET    | `/resouces/`      | `{}`       | Yes            | Gets all the resources for the current user. |
| POST   | `/resouces/`      | `{ip_address, ram, cores, cpus, gpus, price, machine_name}`| Yes | Adds a resource to the current users profile |
| PUT    | `/resouces/{resource_id}`      | `{}`       | Yes            | *NOT IMPLEMENTED*                            |
| DELETE | `/`      | `{resource_id}` | Yes       | **DEPRECATED**: Use `/{resource_id}` instead.|
| DELETE | `/resouces/{resource_id}` | `{}` | Yes          | Deletes resources with `resource_id`         |

### Jobs (`/jobs`)
| method | endpoint    | parameters | requires token | Description                             |
|--------|-------------|------------|----------------|-----------------------------------------|
| GET    | `/jobs/`         | `{}`       | Yes            | Gets all the jobs for the current user. |
| GET    | `/jobs/{job_id}` | `{}`       | Yes            | Gets job <job_id> for the current user. |
| POST   | `/jobs/`         | `{workers, cores, memory, timeslot_id, price, source_files, input_files}` | Yes | Adds a job to be run. | 
| PUT    | `/jobs/{job_id}` | `{}`       | Yes            | *NOT IMPLEMENTED*                       |
| DELETE | `jobs/{job_id}`  | `{}`       | Yes            | Deletes job with `job_id`               |

### Pricing (`/pricing`)
| method | endpoint    | parameters | requires token | Description                             |
|--------|-------------|------------|----------------|-----------------------------------------|
| GET    | `/pricing/` | `{}`       | No             | Returns pricing data for the next 24hrs.|
| POST   | `/pricing/` | `TBD`      | yes            | Inserts price data to the database      |
