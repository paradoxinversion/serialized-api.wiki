Welcome to the serialized-api wiki!
# (Rough) Road Map

## Serialized
A platform where people can create running stories (Serials) and add new parts (Serial Parts) to them. People can log in, sign up, and show basic support for authors they like. The following points are in no particular order. 

1. Users can register, sign in, and log out.
2. Users can edit profile information/password.
3. Users can start serial stories.
4. Users can edit serial story overviews.
5. Users can add parts to serials they own.
6. Users can edit serials they own.
7. Users can delete Serials they have created.
8. Users can delete Serial Parts they have created.
9. Users can comment on Serials and Serial Parts.
10. Users can 'like' Serial Parts.
11. Users can follow Serials to get updated when those Serials are updated.
12. Admin users can edit or delete any users.
13. Admin users can change permissions of other users.
14. Admin users can suspend Readers and Authors for a set amount of time.
15. Admin users can ban users permanently.
---
# Schemas
## Users
- email : string
- username : string
- firstName : string
- lastName : string
- password : string
- birthdate : date
- biography : string
- token : string
- role : Role

## Serial
- title : string
- genre : Genre
- description : string
- nsfw : boolean
- creationDate : date
- authorId : \[User]
- slug : string
- serialParts : \[SerialPart]
- serialComments: \[SerialComment]
- serialSubscriptions: \[User]

## SerialPart
- title : string
- content : string
- creationDate : date
- serialId : Serial
- slug : string

## Genre
- name : string
- description : string

## Roles
- role : string
- accessLevel : number (0-2)

## Likes
- userId : \[User]
- serialId : \[Serial]
- likeDate : date
---
# User Roles
0. Suspended
 - User is not allowed to access the platform, all attempts to authenticate should fail. Suspended users remain banned for a limited amount of time. Banned users should be completely removed (content and all).
1. Reader
- The user has registered, but never created a Serial.
2. Author
- The user is registered and has at least one active serial.
3. Administrator
- The user may execute any administrative task, including removing serials, parts, users, comments, etc.
