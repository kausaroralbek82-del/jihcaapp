# JIHC TeamUp

Author: Kausar  
Student ID: 080626252

JIHC TeamUp is a Flutter + Firebase mobile application for JIHC College students in Taraz. Students can register, sign in, create team invitations, browse projects, request to join teams, comment, like posts, upload images, and chat with team owners.

## Main Features

- Google Sign-In and email/password authentication
- Logout returns the user to the welcome/login flow
- Firestore user documents are keyed by authenticated Firebase UID
- Team post CRUD: create, read, update, delete, archive
- Real-time Firestore streams for posts, comments, chats, notifications, and join requests
- Firebase Storage uploads for avatars, team images, and portfolio images
- Image picking from gallery through `image_picker`
- Minimum 25 screens, including splash, welcome, onboarding slides, login, register, home, team details, create/edit team, categories, search, chat, notifications, profile, settings, portfolio, archive, about, and help
- Bottom navigation with Home, Teams, Chat, Alerts, and Profile tabs
- Loading, empty, and error states are handled with friendly UI
- Blue and white accent theme is used across the app

## Firebase Collections

### `/users/{uid}`

The document ID is the authenticated Firebase UID.

```json
{
  "fullName": "Kausar",
  "email": "student@example.com",
  "bio": "",
  "avatarUrl": "",
  "skills": ["Flutter", "Design"],
  "createdTeams": ["postId"],
  "joinedTeams": [],
  "createdAt": "Timestamp"
}
```

### `/team_posts/{postId}`

Main CRUD entity for team invitations.

```json
{
  "title": "Need Flutter Developer",
  "description": "Project description",
  "category": "Hackathons",
  "ownerId": "firebaseUid",
  "ownerName": "Kausar",
  "ownerAvatar": "",
  "imageUrl": "",
  "likesCount": 0,
  "commentsCount": 0,
  "membersCount": 1,
  "maxMembers": 5,
  "tags": [],
  "createdAt": "Timestamp",
  "isArchived": false
}
```

### Other Collections

- `/comments/{commentId}` stores post comments
- `/likes/{postId_uid}` stores likes
- `/chats/{chatId}/messages/{messageId}` stores private chat messages
- `/notifications/{notificationId}` stores user notifications
- `/join_requests/{postId_uid}` stores join requests

## Security Rules

Firestore rules are included in `firestore.rules`. They restrict user profile editing to the matching authenticated UID and restrict post updates/deletes to the owner. Storage rules are included in `storage.rules`.

## Screenshots

Add screenshots for the final GitHub submission in this section:

- Splash / Welcome
- Login / Register
- Home Feed
- Team Details
- Profile / About App

## Build APK

For a smaller APK for most modern Android phones:

```bash
flutter build apk --release --target-platform android-arm64 --split-per-abi
```

Output:

```text
build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

For all Android CPU types:

```bash
flutter build apk --release --split-per-abi
```

## Demo Checklist

- Show Firebase Authentication user after login/register
- Show Firestore `/users` and `/team_posts`
- Create a team post
- Edit the team post
- Delete or archive the team post
- Upload an image
- Open app on a real phone for the 3-minute demo
