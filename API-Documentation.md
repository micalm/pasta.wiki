Last update: 2022-05-28

## Disclaimer
This document describes available endpoints for Pasta REST API v1(.0.0).
Pasta is still in development, without a stable release.
Everything (endpoints, parameters and responses) may change without notice and this document will not always be instantly updated.

## Basic Information
Every endpoint is described only as a path. That means you must add the base address when attempting to connect to Pasta. I assume you know what that is for your instance. In the examples below that base is `https://pasta.mical.cloud/api/v1`. Payloads are formatted as JSON. The following HTTP Headers are expected (not required; some weird stuff might happen if you don't include them, until the API is finished and tested):
- `Content-Type: application/json`
- `Accept: application/json`

## Authentication
No authentication was implemented yet. It will be most likely based on API keys and using Bearer authentication. If you want to prepare for the future - or pass time while implementing something that may not be used - you may add an authentication header to your requests:
- `Authorization: Bearer <token>`

where `<token>` will be your API key. This header will be ignored for now.


## Endpoints
Endpoint syntax goes as follows:
`METHOD /path/{parameter}[/{optional-parameter}]`
For example:
- Method is *GET*
- Path is *tell-me-about-apis*
- Parameter is *please*
- Optional parameter is not used
`GET /tell-me-about-apis/please`

Is that clear? I hope so. Let's dive in.

### Creating a new pasta
`POST /p/`

#### Parameters
| Name     | Type   | Description            | Rules                                                                                        |
|----------|--------|------------------------|----------------------------------------------------------------------------------------------|
| content  | string | The body of your pasta | Should not be null                                                                           |
| author   | string | Author name            | Between 1 and 255 chars; If you don't want to provide a name, "Anonymous" should be put here |
| language | string | Pasta syntax           | Optional; Syntax to use for code coloring; See https://codemirror.net/mode/                  |
| key      | string | Password               | Optional; Between 8 and 255 chars when present; Encryption key will be derived from it.      |

#### Responses
**201 Created** - Successfully created a new pasta
| Name       | Type    | Description                                                 |
|------------|---------|-------------------------------------------------------------|
| content    | string  | The body of your pasta; Base64-encoded if encrypted         |
| author     | string  | Author name                                                 |
| language   | string  | Syntax to use for code coloring                             |
| encrypted  | boolean | Optional; Indicates if this pasta is encrypted              |
| uuid       | string  | Pasta UUID; Use this to access your pasta                   |
| updated_at | string  | Time & date of last update of this pasta; for sanity checks |
| created_at | string  | Time & date when this pasta was created                     |

**422 Unprocessable Content** - Unable to create a pasta with the provided data
| Name            | Type   | Description                                                                                                                     |
|-----------------|--------|---------------------------------------------------------------------------------------------------------------------------------|
| message         | string | Error message; A brief description what is wrong with your request                                                              |
| errors          | object | Object containing detailed information on errors for each key provided in your JSON that failed validation                      |
| errors.author   | array  | For example, when something is wrong with your *author* field, this array will contain 0 or more messages describing the errors |
| errors.author.0 | string | For example "The author must be at least 1 characters."                                                                         |
| errors.author.1 | string | Another message, if the _author_ field failed more than one rule of validation                                                  |

### Getting a previously created pasta
`GET /p/{uuid}[/{password}]`

#### Parameters
No parameters used here.

#### Responses
**200 OK** - Succesfully retrieved a pasta
| Name       | Type    | Description                                                 |
|------------|---------|-------------------------------------------------------------|
| uuid       | string  | Pasta UUID                                                  |
| author     | string  | Author name                                                 |
| content    | string  | The body of your pasta                                      |
| language   | string  | Syntax to use for code coloring; Null if not applicable     |
| encrypted  | boolean | Indicates if this pasta is (was) encrypted                  |
| created_at | string  | Time & date when this pasta was created                     |
| updated_at | string  | Time & date of last update of this pasta; for sanity checks |

**404 Not Found** - Cannot find pasta with that UUID/password combination
| Name            | Type   | Description                                                        |
|-----------------|--------|--------------------------------------------------------------------|
| message         | string | Error message; A brief description what is wrong with your request |

> Notice: To make life harder for bots guessing UUIDs and/or passwords, wrong password also means 404. This
> is to prevent enumerating pastas and bruteforcing passwords for them, **not** make your life using the
> API harder.

### Getting a diff between a pasta and it's parent
`GET /p/diff/{uuid}/{parentUuid}[?key={key}][&parentKey={parentKey}`

#### Parameters
No parameters used here.

#### Responses
**200 OK** - Succesfully retrieved a pasta
| Name       | Type    | Description                                                 |
|------------|---------|-------------------------------------------------------------|
| pasta      | object  | Pasta object                                                |
| parent     | object  | Pata object                                                 |
| diff       | string  | A `diff -u` compatible diff string                          |

**404 Not Found** - Cannot find pasta with that UUID/password combination
| Name            | Type   | Description                                                        |
|-----------------|--------|--------------------------------------------------------------------|
| message         | string | Error message; A brief description what is wrong with your request |

## Examples

@todo