![image](https://user-images.githubusercontent.com/26754137/227812737-a236d932-2906-4481-b93b-31f04a66915b.png)


# Backend Routes
## Users
`GET /api/users`
  * Return a list of all users.

`GET /api/users/<userId>`
  * Returns data of a specific user.

## Sessions
`GET /api/auth`
  * Returns the information of the logged in user

`POST /api/auth/signup`
  * Signs a new user up

`POST /api/auth/login`
  * Logs a user in

`DELETE /api/auth`
  * Logs user out

## Companies
`GET /api/companies`
  * Gets a list of all companies and their information

`GET /api/companies/<id>` 
  * Gets information about a specific company

`POST /api/companies` 
  * Creates a new company

`PUT /api/companies/<id>` 
  * Updates a company

`DELETE /api/companies/<id>` 
  * Deletes a company

## Job Listings
`GET /api/jobs`
  * Get all job listings (or filtered results)

`POST /api/companies/<id>/jobs`
  * Create a job listing

`PUT /api/jobs/<id>`
  * Edit a job listing

`DELETE /api/jobs/<id>`
  * Delete a job listing

## Posts
`GET /api/posts`
  * Gets a list of all posts

`GET /api/posts/<id>`
  * Gets information about a specific post

`POST /api/users/<id>/posts`
  * Creates a new post

`PUT /api/posts/<id>`
  * Updates a post

`DELETE /api/posts/<id>`
  * Deletes a post
