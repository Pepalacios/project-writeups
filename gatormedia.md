# GatorMedia

**San Francisco State University, software engineering course, fall 2022. Team of six.**

GatorMedia is a web app where SF State students and faculty share and download photos, videos, music and documents.

![GatorMedia home page with category filters and a grid of posts](images/gatormedia-home.png)

## My part

I worked mostly on the back end:

- Built user authentication, and the authentication for posts and search.
- Built validation for transactions between buyers and sellers.
- Helped design the database tables and load the data.
- Helped write the middleware that connects sign-in to the front end, with our back-end lead.

## What it looks like

**Viewing a post.** Each post shows its file type, size, price and tags.

![A post page with an image, price, tags and a download button](images/gatormedia-post.png)

**Messaging.** Buyers contact sellers through a built-in inbox.

![The inbox with a list of messages and one open message](images/gatormedia-inbox.png)

**Signing in.** Users register with an SF State email.

<img src="images/gatormedia-signin.png" alt="The sign-in form" width="420">

*These screenshots show the team's most recent version of the interface, running with made-up sample data.*

## How it's built

| Layer | Technology |
|---|---|
| Front end | React, React Router, styled-components, Formik |
| Back end | Node.js and Express REST API |
| Database | MySQL |
| Sign-in | Server-side sessions, with passwords hashed using bcrypt |
| Uploads | Multer for files, Sharp for images |
| Hosting | Two AWS EC2 instances, one for the app and one for the database |

The code isn't included because it was written with teammates for a course.
