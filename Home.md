# Better Book Bundle Builder API documentation

The base part of the URI path for the bundles API is `/api`

The following sections describe each API endpoint.

## Obtain all bundles

- Request:
  - Method:
  - Path: 
  -  Body: 
- Response:
  - Success:
    - Status code: 
    - Content-Type: 
    - Body example:

    ```json
      {
        "bundles": [
          {
            "id": 1,
            "name": "bundle1",
            "description": "description of bundle 1"
          },
          {
            "id": 2,
            "name": "bundle2",
            "description": "description of bundle 2"
          },
          ...
        ]
      }
    ```
- Errors
  - Status Code:

    - Body:

    ```json
       {
         "error":,
         "uri": 
       }
    ```

---

## Obtain a specific bundle

- Request:
  - Method:
  - Path: 
    - Path parameters:
  - Body:
- Response:
  - Success:
    - Status code: 
    - Content-Type:
    - Body:
 
    ```json
        {
          "id": 1,
          "name": "bundle1",
          "description": "description of bundle 1"
          "books": [  
            {
              ...
            }
          ]
        }
    ```

 - Errors:
   - Status Code: 

     - Body:
     ```json
       {
         "error":,
         "uri": 
       }
     ```
---

## Create a Bundle

- Request:
  - Method:
  - Path: 
  - Content-Type: 
  - Body:

```json
  {
    "name": "bundle1",
    "description": "description of bundle 1"
  }  
```

- Response:
  - Success:
    - Status code:
    - Headers:
      - Location: 
    - Content-Type: 
    - Body example:
 
    ```json
      {
        "status" : ,
        "uri": 
      }
    ```
 - Errors:
   - Status Code: 

   - Body:

     ```json
        {
          "error":,
          "uri": 
        }
     ```
---

## Update a Bundle

- Request:
  - Method: 
  - Path: 
    - Path parameters:
      - id -
  - Content-Type: 
  - Body:

```json
  {
    "name": "bundle11",
    "description": "description of bundle 11"
  },  

```

- Response:
  - Success:
    - Status code:
    - Content-Type:
    - Body example:
 
    ```json
      {
        "status" : ,
        "uri": 
      }
    ```

- Errors:
  - Status Code:

    - Body:

    ```json
      {
        "error":,
        "uri": 
      }
    ```

---

## Delete a Bundle

- Request:
  - Method: 
  - Path: 
    - Path parameters:
      - x - 
  - Content-Type: 
  - Body: none

- Response:
  - Success:
    - Status code:
    - Content-Type:
    - Body example:
 
    ```json
      {
        "status" : ,
        "uri": 
      }
    ```

- Errors:
  - Status Code:

    - Body:

    ```json
      {
        "error":,
        "uri": ,
      }
    ```
  
---

## Associate a Book with a Bundle

- Request:
  - Method: PUT
  - Path: 
    - Path parameters:
      - x1 - 
      - x2 - 
  - Content-Type: 
  - Body: none

- Response:
  - Success:
    - Status code:
    - Content-Type: 
    - Body example:
 
    ```json
      {
        "status" : ,
        "uri": 
      }
    ```

- Errors

  - Status Code:

    - Body:

     ```json
       {
          "error":,
          "uri": ,
       }
     ```
---


