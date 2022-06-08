# Technology

## Frontend
TypeScript<br>
React<br>
Redux toolkit?<br>
Responsive: True<br>

## Backend
AWS:  API Gateway lambda<br>
DB: RDS<br>

## General(Role1)
file-upload<br>
Delete(Only own image)<br>
Imagelist<br>
Attendance check<br>
Upload Image(To be seen by everyone which entered event page<br>
Download(If possible)<br>
Preview(If possible)<br>

## Admin(Role2)
Manage member<br>
See Members list<br>
Authentication<br>
Send invitations
→Manage who are attending<br>
Issue invitationURL<br>


## Login、Signup(役割3)
Admin、general Signup and Login<br>
That's bound with invitations, so it's could be done related to invitations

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
URLを送る→参加・不参加を確定→ページに入れる<br>
