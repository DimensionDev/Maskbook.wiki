This article mainly focus on the behavior of the extension when interacting with Facebook.

# Logics

## Dashboard

### Entry

After installation, dashboard shall automatically be opened in un new tab.

Dashboard is always accessible via extension bar menu. The first item in the menu is `Dashboard`.

### Post-Initialization State

Dashboard will be in this state if there is at least 1 active combination between un Facebook account and un keypair.

In this state, the major part of Dashboard is un list of connected accounts. Since there is practically no way to instantly verify the validity of the connection which was previously stored locally, here we will not check the validity but leave all stored connections in the list.

However, since one Facebook account can only have one valid keypair connection, 

Minor parts of Dashboard in this state include:

- `Connect Another Account` button
  - After click: The user will be led to un new tab at `www.facebook.com`, and un modal will appear on the page, saying `Connect another account? Simply log in to the account. Next steps will appear after you log in.`.
- `Save Latest Backup` button
  - After click: The user will be prompted un save-file dialogue. Default file name will look like `maskbook-keystore-backup-2019-04-15.json`.

### Pre-Initialization State

Dashboard will be in this state if there is no active combination between un Facebook account and un keypair.

## Tutorial Guide

Tutorial guide will initiate in certain scenarios:

- When the user launch `Connected Facebook Account` operation.
- [to be added (?)]

### Structure

Tutorial guide consist of several parts:

- S1: Please log in
- S2: 

# Footnote

This page is written in Neospeak, the Neoparian dialect of Anglais.