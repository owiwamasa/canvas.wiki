# Authentication Routes (url_prefix: '/api/auth')
- GET ('/') => Authorizes user
- GET ('/unauthorized') => Redirected to this route when authorization fails
- GET ('/logout') => Logs out user
- POST ('/login') => Logs in user
- POST ('/signup') => Creates new user

# User Routes (url_prefix: '/api/users')
- GET ('/') => Returns all users
- GET ('/<int:id>') => Returns single user
- PUT ('/<int:id>') => Edits isArtist boolean to true or false for a user
- PUT ('/<int:id>/completed') => Increments number of completed jobs for a user

# Artist Page Routes (url_prefix: '/api/artist-pages')
- GET ('/') => Returns all artist pages
- GET ('/<int:id>') => Returns a single artist page
- POST ('/') => Creates a new artist page
- PUT ('/<int:id>') => Edits an artist page
- DELETE ('/<int:id>') => Deletes an artist page

# Post Routes (url_prefix: '/api/posts')
- GET ('/') => Returns all posts
- POST ('/') => Creates a new post
- PUT ('/<int:id>') => Edits a post
- DELETE ('/<int:id>') => Deletes a post

# Job Routes (url_prefix: '/api/jobs')
- GET ('/') => Returns all jobs
- POST ('/') => Creates a new job
- PUT ('/<int:id>') => Edits a job
- DELETE ('/<int:id>') => Deletes a job
- PUT ('/<int:id>/accepted') => Edits accepted boolean for a job
- PUT ('/<int:id>/completed') => Edits completed boolean for a job and adds completed artwork

# Artist-Type Routes (url_prefix: '/api/artist-types')
- GET ('/') => Returns all artist-types

# Artist-Type List Routes (url_prefix: '/api/artist-type-list')
- GET ('/') => Returns all artist-type lists
- POST ('/') => Creates a new artist-type list
- DELETE ('/<int:id>') => Deletes an artist-type list

# Review Routes (url_prefix: '/api/reviews')
- GET ('/') => Returns all reviews
- POST ('/') => Creates a new review

# Conversation Routes (url_prefix: '/api/conversations')
- GET ('/') => Returns all of the current user's conversations
- POST ('/') => Creates a new conversation

# Message Routes (url_prefix: '/api/messages')
- GET ('/') => Returns all messages
- POST ('/') => Creates a new message