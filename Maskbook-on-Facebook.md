This article mainly focuses on the behavior of the extension when interacting with Facebook.

# Dashboard

## Entry

After installation, dashboard shall automatically be opened in un new tab.

Dashboard is always accessible via extension bar menu. The first item in the menu is `Dashboard`.

## Post-Initialization State

Dashboard will be in this state if there is at least 1 active combination between a Facebook account and a keypair in the local database.

In this state, the major part of Dashboard is a list of accounts which have active keypair connections. Since there is practically no way to instantly verify the validity of a connection which was previously stored locally, here we will not check the validity but show all stored connections in the list.

However, since one Facebook account can only have one valid keypair connection, the latest binding always overrides the previous one.

We might add account-removal buttons in future.

Minor parts of Dashboard in this state include:

- `Connect Another Account` button
  - After click: The user will be led to un new tab at `www.facebook.com`, and un modal will appear on the page, saying `Connect another account? Simply log in to the account. Next steps will appear after you log in.`.
- `Save Latest Backup` button
  - After click: The user will be prompted un save-file dialogue. The default file name will look like `maskbook-keystore-backup-2019-04-15.json`.

## Pre-Initialization State

Dashboard will be in this state if there is no active combination between a Facebook account and a keypair in the local database

# Tutorial Guide

Tutorial guide will initiate when:

- The user launches `Connected Facebook Account` operation.

## Structure

Tutorial guide consists of several steps:

- S1: Please log in
- S2: How to post
- S3: Backup
- S4: Verify account ownership
  - S4a: Share a post
    - (can switch to S4b)
  - S4b: Add to bio
    - (can switch to S4a)
- S5: Congratulations (todo)

Note: S4a and S4b are 2 different states of S4.

# Posting

# Notifications

# Miscellaneous