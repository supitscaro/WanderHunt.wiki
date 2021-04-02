# User Facing Routes

## `/`
This page is going to display two columns of posts. The most recent posts that were made to our site will be displayed in the larger right hand side column.  The right hand column will show groupings of posts by either activity name or location. It will also show a navigation bar at the top of the page with a log in/ sign up button.  The navigation bar will show a profile photo once the user is logged in.  It will also display post button when they are logged in which will allow them to create new posts.  
- `GET /` 

## `log-in`
This page will allow the user to enter their username and password.  It will have buttons for submit or cancel.  
- `GET /log-in`
- `POST /log-in`

## `sign-up`
This page allows the user to sign up for the website.  It will have a form to complete with username, email, password, and confirm password fields.
- `GET /sign-up`
- `POST /sign-up`

## `users/:id`
This page will display the profile picture of the associated username as well as a description and id.  It will show a list of products that the user has commented on below the profile information at the top of the page. It will have an edit profile button which will take them to the settings page that auto-populates with existing data and allows edits to the profile.
- `GET /:username`

## `users/:id/settings`
This page has a profile and header photo for your profile that you can see and edit. You can also edit your personal information such as name and short description.
- `GET /:id/settings`
- `PUT /:id/settings`

## `/post/:id`
This page displays a page view of one post.  The information for the post will be contained in a large column on the right hand side of the page.  It will have a title and description that belong to the id.  It will have any pictures that the user uploaded for the activity.  There will also be a section displaying the author of the activity. Below the post of the activity is a comment board with comments that users have made about the activity. There will be a section for logged in users to add comments to the discussion board with a submit button. The smaller left hand column will contain several other activities that are related to the one that the user is viewing.  At the top of the column there is a button that when clicked navigates to an external site with more information about the activity.
- `GET /post/:id`
- `POST /post/:id`

## `/post/create`
This page has a form that takes in several inputs for information about the activity to be posted.  There will be a submit or cancel button at the bottom. When the post is created, it will redirect to our `/post/:id` to display the new post.  Hitting cancel will take the user to the root directory.
- `GET /post/create`
- `POST /post/create`

## `/post/:id/edit`
Users can only get to this page if they are the original author.  This page has a form that takes in several inputs for information about the activity to be posted.  The information will be auto-populated with information from the original post.  There will be a submit or cancel button at the bottom. When the post is created, it will redirect to our `/post/:id` to display the new post.  Hitting cancel will take the user back to the unedited post.
- `GET /post/:id/edit`
- `PUT /post/:id/edit`
