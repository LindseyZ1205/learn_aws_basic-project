# Practice Task: Create and Securely Store AWS IAM User Credentials

## Objective

Your goal is to create a set of Access Key credentials for your existing AWS IAM User and store them securely in LastPass.

This is your first hands-on experience with AWS identity credential management. We won't actually use these keys for anything today, but they're the foundation for every AWS project going forward — think of it as picking up your employee badge before your first day on the job.

## How-to Guide

1. Read the tutorial: [Creating Credentials for Your AWS IAM User: Issuing a Badge to Your "Cloud Employee"](https://github.com/easyscale-academy/learn_aws_basic-project/tree/03-Create-AWS-Credentials/)
2. Log in to the AWS Console, navigate to the IAM service, and locate your IAM User
3. Open the **Security credentials** tab and create a new Access Key
4. Immediately save both the Access Key ID and Secret Access Key to LastPass
5. Delete the temporarily downloaded CSV file

**Estimated time: 15–20 minutes** (including tutorial reading)

## Checklist

- [ ] **Read the tutorial** — Understand what the Access Key ID and Secret Access Key each do
- [ ] **Successfully create an Access Key** — Complete the creation process on your IAM User's Security credentials page
- [ ] **Save to LastPass** — Create a new entry in your LastPass Vault with the Access Key ID as the Username, the Secret Access Key as the Password, and a note describing what these credentials are for
- [ ] **Delete the CSV file** — Once you've confirmed the credentials are safely stored in LastPass, delete the downloaded CSV from your computer
- [ ] **Understand the security ground rules** — Be able to name at least two things you must *never* do with these keys (for example: never commit them to GitHub, never send them over chat)