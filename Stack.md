# Technology

## Design
* Figma

## Frontend
* TypeScript
* React
* Redux toolkit
* Responsive: True

## Backend
* AWS:  API Gateway lambda
* Swagger
* DB: DynamoDB(No SQL)

## General(Role1)
* file-upload
* Delete(Only own image)
* Imagelist
* Attendance check
* Upload Image(To be seen by everyone which entered event page
* Download(If possible)
* Preview(If possible)

## Admin(Role2)
* Manage member
* See Members list
* Authentication
* Send invitations→Manage who are attending
* Issue invitationURL<br>


## Login、Signup(Role3)
* Admin、general Signup and Login
* That's bound with invitations, so it's could be done related to invitations

DB model<br>
user: {<br>
isAdmin: boolean<br>
}<br>


member: {<br>
name,<br>
email<br>
password<br>
isAttend<br>
}<br>


event: {<br>
members array<br>
image array<br>
}<br>

## User Flow 
Admin: Issue URL and send invitation by email<br>
-> General: check if attend or not attend and submit<br>
-> General: Signup and login<br>
-> General: Enter event page, Can do image upload and see other people's photo. Admin: See the member list which accept, pending, deny invitations 
