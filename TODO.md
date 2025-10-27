# TODO: Fix Issues and Improve Functionality

## Step 1: Fix Index Page Authentication Status
- [x] Add authentication check to index.html navigation
- [x] Show different nav links based on login status
- [x] Add logout functionality

## Step 2: Fix Demo Notes Ownership
- [x] Update demo notes to be owned by specific demo users
- [x] Add getNotesByAuthor function to storage.js
- [x] Update dashboard to show only user's notes

## Step 3: Add Delete Note Functionality
- [x] Add deleteNote function to storage.js
- [x] Add delete button to note cards in dashboard
- [x] Add confirmation dialog for deletion
- [x] Refresh dashboard after deletion

## Step 4: Integrate Account Manager
- [x] Account.html already exists and functional
- [x] Add account link to navigation in index.html when logged in
- [x] Account page allows profile updates

## Step 5: Fix Broken Buttons and Missing Functions
- [x] Fix editor.js to use authorId instead of author name
- [x] Update viewer.js to show author information with role
- [x] Add getUserById function to storage.js for author lookup

## Step 6: Add Notes Manager
- [x] Notes are properly managed through dashboard
- [x] Users can create, edit, delete their own notes
- [x] Dashboard shows personalized stats and notes

## Step 7: Fix User Identity Awareness
- [x] Web now knows who is logged in via getCurrentUser()
- [x] Dashboard shows user-specific data
- [x] Navigation adapts based on authentication status

## Step 8: Test and Verify All Changes
- [ ] Test login/logout functionality on index page
- [ ] Verify dashboard shows only user's notes
- [ ] Test note deletion functionality
- [ ] Check that demo accounts see their respective notes
- [ ] Test account page profile updates
- [ ] Verify author information shows correctly in viewer
