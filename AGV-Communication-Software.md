## RestAPI 
Currently the communication between the CoLAB and (MiR100) AGV is done with the help of RestAPI. RestAPI is a HTTP based protocol to send and receive information. This is done using GET, PUT, POST and DELETE requests. It is possible to get information from the AGV and to send commands to the AGV. The three types of requests that are currently used are listed below with more information about the specific request. A complete overview of the RestAPI can be found in [mir_mir100_rest_api_2100.pdf](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_MiR/mir_mir100_rest_api_2100.pdf).

To send the requests using Python, the [requests library](https://pypi.org/project/requests/) is used. To be able to send requests, a number of default values must first be set. These are: the host address of the RestAPI and the standard header for the messages.
```
import requests

# MiR RestAPI host
host = 'http://mir.com/api/v2.0.0/'

# Fromat Headers
headers = {}
headers['Content-Type'] = 'application/json'
headers['Authorization'] = '***************' #This authorization key can be found at mir.com/help/api-documentation
```
Below is an overview of the three types of requests used.
***

### GET /missions _(page 128)_
`GET /missions`

**Description**\
Retrieve the list of missions

**Parameters**
| Type | Name | Description | Schema | Default |
|------|------|-------------|--------|---------|
| **Header**| **Accept- Language** _required_ | Language header | enum (en_US,de_DE, es_ES,da_DK, zh_CN) | "UI_API_DEFAULT_LANGUAGE" |
| **Header** | **Authorization** _required_ | Authorization header | enum(UI_API_KEY)||

**Responses**
| HTTP Code | Description | Schema |
|------|------|-------------|
| 200 | Successfully retrieved the list of elements | < GetMissions > array |
| 400 | Invalid ordering or Invalid filters or Wrong output fields or Invalid limits | Error |
| 404 | Not found | Error |

Example Python code:
```
# Get a list with the missions saved in the MiR
get_missions = requests.get(host + 'missions', headers = headers)
```

***

### Post /mission_queue _(page 120)_
`POST /mission_queue`

**Description**\
Add a new mission to the mission queue. The mission will always go to the end of the queue

**Parameters**
| Type | Name | Description | Schema | Default |
|------|------|-------------|--------|---------|
| **Header**| **Accept- Language** _required_ | Language header | enum (en_US,de_DE, es_ES,da_DK, zh_CN) | "UI_API_DEFAULT_LANGUAGE" |
| **Header** | **Authorization** _required_ | Authorization header | enum(UI_API_KEY)||
| **Body** | **Mission_queues** _required_ | The details of the mission_queues | PostMission_queues||

**Responses**
| HTTP Code | Description | Schema |
|------|------|-------------|
| 201 | The element has been created successfully | GetMission_queues|
| 400 | Argument error or Missing content type application/json on the header or Bad request or Invalid JSON | Error |
| 409 | Duplicate entry | Error |

Example Python code:
```
# Post a mission from the mission list in the mission queue
mission_id = {"mission_id": "5d45166e-349d-11eb-b83e-94c6911adace"}
post_mission = requests.post(host +'mission_queue', json=mission_id, headers = headers)
```
***

### GET /status _(page 243)_
`GET /status`

**Description**\
Retrieve the status

**Parameters**
| Type | Name | Description | Schema | Default |
|------|------|-------------|--------|---------|
| **Header**| **Accept- Language** _required_ | Language header | enum (en_US,de_DE, es_ES,da_DK, zh_CN) | "UI_API_DEFAULT_LANGUAGE" |
| **Header** | **Authorization** _required_ | Authorization header | enum(UI_API_KEY)||

**Responses**
| HTTP Code | Description | Schema |
|------|------|-------------|
| 200 | Successfully retrieved the list of elements | GetStatus |
| 400 | Invalid ordering or Invalid filters or Wrong output fields or Invalid limits | Error |
| 404 | Not found | Error |

Example Python code:
```
# Get the current status of the MiR
get_status = requests.get(host + 'status', headers = headers)
```