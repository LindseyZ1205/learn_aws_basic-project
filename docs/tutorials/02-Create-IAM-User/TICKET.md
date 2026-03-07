# Practice Task: Create an IAM User

## Objective

Create your first IAM User — this will be the account you use to log in to AWS every day going forward. By the end, you'll have a secure, properly configured AWS work account.

**Estimated time: 15–20 minutes**

## How-to Guide

1. Read the companion tutorial: [Creating an IAM User: Your Everyday AWS Work Account](https://github.com/easyscale-academy/learn_aws_basic-project/tree/02-Create-IAM-User/)
2. Sign in to the AWS Console with your Root Account (email)
3. Search for "IAM" in the top search bar and open the IAM service
4. In the left-hand menu, click **Users**, then click **Create user**
5. Set the username in `firstname.lastname` format, all lowercase (e.g., `john.doe`)
6. Check **Provide user access to the AWS Management Console**
7. Select **I want to create an IAM user**
8. Select **Custom password** and set your own password
9. **Do not** check "Users must create a new password at next sign-in"
10. On the next step, select **Attach policies directly**
11. Search for and check **AdministratorAccess**
12. Review the details and click **Create user**
13. **Immediately save** the Console sign-in URL, username, and password to LastPass
14. Take a screenshot of the IAM Users list page showing the user you just created

## Checklist

- [ ] **Read the tutorial** — Read the companion tutorial in full and understand what each setting does
- [ ] **Create the IAM User** — Username follows `firstname.lastname` format, all lowercase
- [ ] **Configure the right options** — Console access enabled, custom password set, password-reset requirement left unchecked
- [ ] **Assign permissions** — Attach the AdministratorAccess policy to your IAM User
- [ ] **Save credentials to LastPass** — Create a new LastPass entry with the Console URL, username, and password
- [ ] **Submit a screenshot** — Screenshot the IAM Users list page showing your `firstname.lastname` user and send it to your mentor