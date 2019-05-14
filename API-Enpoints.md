#### Overview of the api's endpoints:

- [account](#account-account)
- [authentication](#authenticate-auth)
- [resources](#resources-resources)
- [jobs](#jobs-jobs)
- [pricing](#pricing-pricing)

#### Requests 

All endpoint requests should be extended from `/api/v1`. For instance an authentication request should be made to `/api/v1/auth/`.

Each endpoint supports the four basic basic HTTP verbs:

| Verb   | Action |
| ------ | ------------------------------------ |
| GET    | Retrieves data from an endpoint      |
| POST   | Submits new data to an endpoint      |
| PUT    | Updates existing data at an endpoint |
| DELETE | Removes data from an endpoint        |

#### Responses:

The api returns all responses as JSON data with at minimum the following fields.

| Field          | Description                                                      |
|----------------|------------------------------------------------------------------|
| success        | Boolean value based on whether the call was successful.          |
| error          | Null if success is true; otherwise an appropriate error message. |
| message        | Human friendly message describing the interaction with the api.  |

Note: Some responses will contain more fields than laid out here. For instance a successful authentication request will return a [json web token](https://jwt.io/).

#### Response Codes:
Where possible the api attempts to stick to return the most appropriate status code based on the list of [http status codes](https://www.restapitutorial.com/httpstatuscodes.html).

###### The following endpoints are laid out in the following format:
| Column Header  | Description                                                   |
|----------------|---------------------------------------------------------------|
| Method         | The HTTP method by which to interact with the endpoint.       |
| endpoint       | The endpoint to interact with.                                |
| parameters     | The request body sent to the server.                          |
| requires token | The endpoint requires a jwt token for successful interaction. |

***

### Account (`/api/v1/account`)

##### Get a user's account information

###### Request

```bash
GET https://api.deepmarket.cs.pdx.edu/api/v1/account/
```

###### Response
```bash
{
    "success": true,
    "error": null,
    "message": "Successfully fetched customer information.",
    "customer": {
        "credits": 20,
        "_id": "5c84a6d58eaea68613cb7e0e",
        "firstname": "Barbara",
        "lastname": "Streisand",
        "email": "user@email.com",
        "password": "$2b$10$xIv9Y9VEWuZUpFAk1suGw.B/TsVt2b2vuyh7tCZqhQWzUOvTYsAZu",
        "status": "Active",
        "createdOn": "2019-03-10T05:55:33.801Z",
        "updatedOn": "2019-03-10T05:55:33.801Z",
        "__v": 0
    }
}
```

```bash
{
    "success": true,
    "error": null,
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVjODRhNmQ1OGVhZWE2ODYxM2NiN2UwZSIsImlhdCI6MTU1NzgwNTgxNX0.3bRd7VVaqU7g88Vr0HJVx1eLtMiX_ofQ3t_hZkQq98A",
    "auth": true
}
```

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
