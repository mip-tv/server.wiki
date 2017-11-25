Documentation of available server API hooks

## /stats/

#### Get amount of (unique) servers visited
- `GET` /stats/servers
- **Parameters:**
  * string `userId`
- **Return:**
  * object 
    `{ dataPoints: [ { timestamp: integer, serversVisited: integer } ] }`  
     

#### Get most connected countries
- `GET` /stats/countries
- **Parameters:**
  * string `userId`
- **Return:**
  * object 
    `{
        data: [ float ],
        color: [ string (Hex) ],
        labels: [ string ]
    }`

## Upload
#### Upload tracking data
- `POST` /upload
- **Parameters:**
    * object data `{
            keys: Array,
            entries: Array
        }`
  * string `userId`
- **Return:**
  * "hello world"
