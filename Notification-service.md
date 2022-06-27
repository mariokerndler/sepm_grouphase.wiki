# Backend notification service
Create a endpoint to fetch notifications of a specific user.

This service/endpoint will be used to store notifications of a specific user.
For example:
An user creates a new commission and an artist wants to takes this commission. The user should be notified of any possible request for this commission. And the artists that want to take this commissions should be notified if the user accepts/rejects their offer. This will be done over the notification service.

The issue to this feature: #101.

## Endpoints

These are APIs that we need to provide:

| Methods | Urls | Actions |
| ------ | ------ | ------ |
| GET | /api/v1/notifications?userId=[id] | retrieve all notifications of user |
| GET | /api/v1/notifications?userId=[id]action=[action] | retrieve all notifications of user with a given action | 
| PUT | /api/v1/notifications?userId=[id] | updates the notification of a user |

## Diagrams
### ER-Diagram
![notification_service_diagram](https://user-images.githubusercontent.com/28046379/176010077-a6ed4e91-5d5d-4a64-b1e7-e5aa4d78783d.png)


* enum should maybe be updated. Split the COMMISSION into two: COMMISSION_INFO, COMMISSION_REQUEST

### Sequence-Diagram
![notification_service](https://user-images.githubusercontent.com/28046379/176010091-39830904-26e3-486b-898b-8f48d069ed24.png)


