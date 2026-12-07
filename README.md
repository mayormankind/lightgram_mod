# Lightgram

A social app for a believers community, built with React and Firebase. It has a home feed, a stories library, saved posts, notifications, a menu and a profile page.

## What it does

- Sign in or create an account with email and password through Firebase Auth
- Browse a home feed of posts with likes and comments
- Write a post with text and preview a picked photo or video
- Save posts to view later
- Read stories in the library and open one story to read it in full
- Check notifications and open the menu for friends and groups
- View a profile page

## Please note

This is an early project from 2022. Much of the content is sample data baked into the code. The feed posts, notifications and stories use hardcoded entries. The story bodies are placeholder text. The create post screen lets you type text and preview a picked photo, but it does not save the post anywhere in this version. The Games page is a placeholder header, not a working game section.

## Tech stack

- React 17 with Create React App 5
- React Router 5
- Firebase 9 for Auth
- Material-UI 4
- styled-components 5

## Project structure

- `src/App.js` - routes for sign in, sign up, home, stories, notifications, menu, profile, saved posts and single stories
- `src/sign/` - SignIn, createAccount and NewUserForm
- `src/Main/` - Home, Library, Menu, Notifications and Games
- `src/Home/` - MakePost, PostCard, CommentBox, EventAnnouncer and savedPosts
- `src/Library/` - LibraryStories, StoryStore, LibraryStory, Modal and BackColor
- `src/Menu/` - FriendModal and GroupModal
- `src/Profile/` - Profile
- `src/subComponent/` - HeadNav, Header, NavBar and Posts
- `src/json/db.json` - sample stories data
- `src/firebase.js` - Firebase app setup
- `public/images/` - sample images and a video used in the app

## How to run it

1. Run `npm install`.
2. Run `npm start` to open the app at http://localhost:3000.
3. Run `npm run build` for a production build in the `build` folder.
4. Run `npm test` to launch the test runner.

Sign in needs a Firebase project. The config in `src/firebase.js` points at the original lightgram-mod project, so you will need that project or your own Firebase project to sign in.

## Status

This is an early project from 2022. It is kept here as it was built.
