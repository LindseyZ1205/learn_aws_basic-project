# Creating Credentials for Your AWS IAM User: Giving Your "Cloud Employee" a Badge

## 📋 What You'll Learn

By the end of this section, you'll be able to:

- Understand what AWS Credentials are (Access Key + Secret Key)
- Create an Access Key for an IAM User in the AWS Console
- Securely store your Credentials in the LastPass password manager

## 🎯 Why This Matters

Imagine you've just started a new job. HR has set up your employee profile — your name and ID are in the system — but they haven't given you a badge yet. Without a badge, you can't get into the office, swipe through the turnstiles, or use any of the company's facilities.

AWS works the same way. You've already created an IAM User (basically registering a "cloud employee" in the system), but that employee doesn't have a badge yet — in other words, no **Credentials**.

Without Credentials, your IAM User is like someone who has a name on file but can't get through the door: the system knows they exist, but they can't prove who they are, so they can't do anything.

Today, we're going to issue that badge — by creating a set of **Access Keys** and storing them somewhere safe.

---

## 📝 Before You Begin

This tutorial assumes:

- You have an AWS account and can log in to the AWS Console
- You've already created an IAM User (if not, complete that step first)
- You have LastPass (or another password manager) installed and set up

---

## 📖 The Core Concept: What Is an Access Key?

An AWS Credential consists of two parts that always come as a **matched pair**:

**Access Key ID** — Think of this as your employee ID number. It tells AWS "who you are." It looks like this: `` AKIAIOSFODNN7EXAMPLE ``

**Secret Access Key** — Think of this as your password or fingerprint. It proves "you really are who you claim to be." It looks like this: `` wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY ``

Here's another way to think about it: the Access Key ID is like your bank card number (okay to share in certain contexts), while the Secret Access Key is like your PIN (never share it with anyone). Together, they complete the authentication process.

**Where will you use these?** This Credential pair will come up in many scenarios down the road — configuring the AWS CLI on your local machine, letting your code call AWS services, connecting deployment tools to AWS, and more. You don't need to worry about the specifics right now. Just know that this is something important you'll need later, and your job today is to keep it safe.

---

## 💻 Hands-On: Creating Your Access Key

The whole process takes about 5 minutes.

### Step 1: Navigate to the IAM User Details Page

After logging in to the AWS Console, type "IAM" in the search bar at the top and click to open the **IAM** service.

In the left-hand navigation menu under **Access Management**, find and click **Users**. You'll see the list of IAM Users you've created.

Click the username of the user you want to create Credentials for (e.g., `` bedrock-api-user ``) to open their details page.

![01-create-credentials.png](./img/03-Create-AWS-Credentials/03-Create-AWS-Credentials-1.png)

### Step 2: Open the Security Credentials Tab

On the user details page, you'll see a row of tabs across the top: **Permissions**, **Groups**, **Tags**, **Security credentials**, **Last Accessed**.

Click the **Security credentials** tab.

The page will expand to show several sections: Console sign-in, Multi-factor authentication (MFA), and — the one we're looking for — **Access keys**.

On the right side of the **Access keys** section, you'll see a bordered **Create access key** button. Click it.

![01-create-credentials.png](./img/03-Create-AWS-Credentials/03-Create-AWS-Credentials-2.png)

### Step 3: Choose Your Use Case

After clicking Create access key, you'll land on a new page where AWS asks how you plan to use this Key. Several options are listed:

- **Command Line Interface (CLI)** — For use in a terminal/command line
- **Local code** — For use in code on your local development environment
- **Application running on an AWS compute service** — For apps running on AWS
- **Third-party service** — For third-party integrations
- **Application running outside AWS** — For apps running outside AWS
- **Other** — Anything else

Select **Command Line Interface (CLI)**. This is the most common choice, since the first thing we'll do with this Key is configure the AWS CLI in your terminal.

After selecting it, a yellow **Alternatives recommended** banner will appear at the bottom, suggesting you consider other authentication methods. This is a standard AWS security suggestion — good to be aware of, but it won't affect what we're doing.

Below the banner, check the box that reads **"I understand the above recommendation and want to proceed to create an access key."**

Then click **Next** in the bottom-right corner.

![02-create-credentials.png](./img/03-Create-AWS-Credentials/03-Create-AWS-Credentials-3.png)

### Step 4: Add a Description Tag (Optional but Recommended)

The next page lets you add a description tag to this Key. This step is optional, but highly recommended.

In the **Description tag value** field, write a brief note, such as:

`` For learning AWS services and personal portfolio project ``

This description helps you identify what this Key is for later on — especially valuable once you have multiple Keys floating around.

Once you've filled it in, click **Create access key**.

### Step 5: Save Your Credentials! (The Most Critical Step)

⚠️ **This is the single most important step in the entire process!**

After successful creation, the page will display your Access Key ID and Secret Access Key.

**Pay close attention to this warning: the Secret Access Key is shown only once, on this page!** The moment you navigate away, the Secret Access Key is gone forever. If you close the page without saving it, that Key is effectively dead — your only option is to delete it and create a new one.

You need to do two things right now:

**First: Click the Download .csv file button** to download a CSV file containing both Keys. This is a temporary backup to make sure you don't lose the Key due to a copy-paste mishap.

**Second: Immediately save your Credentials to LastPass.** Here's how:

1. Open your LastPass Vault
2. Click the red **+** button in the bottom-right corner and select the **Password** type
3. Fill in the following:

| Field<br> | What to Enter<br> |
| --- | --- |
| **Name**<br> | `` AWS IAM - bedrock-api-user Access Key `` (or your username)<br> |
| **URL**<br> | `` https://console.aws.amazon.com ``<br> |
| **Username**<br> | Paste your **Access Key ID**<br> |
| **Password**<br> | Paste your **Secret Access Key**<br> |
| **Notes**<br> | Add reference notes (see example below)<br> |
**Notes example:**

```
AWS Account: [your AWS Account ID]
IAM User: bedrock-api-user
Created: 2025-01
Purpose: Learning AWS services / personal projects
Description: For learning AWS services and personal portfolio project

Important reminders:
- The Secret Key is displayed only once — this is the only backup
- Never share with anyone
- Never commit to GitHub
- Rotate every 3–6 months

```

4. Click Save

**Once saved**, go ahead and delete the CSV file you downloaded — LastPass now has a complete backup. Keeping the CSV around is actually a security risk (if someone else accesses your computer, the file is right there in the open).

Finally, click **Done** to wrap up the process.

---

## ⚠️ Security Ground Rules

This Credential pair is like the password to your bank account. Anyone who has it can operate AWS resources in your name — and those operations cost real money. So:

❌ **Never** hardcode your Key in source code and push it to GitHub — this is the single most common security incident. There are automated bots that constantly scan GitHub for leaked AWS Keys.

❌ **Never** send your Key through WeChat, email, Slack, or any other messaging tool

❌ **Never** write your Key on a sticky note and tape it to your monitor

✅ **Only** store it in LastPass (or another password manager)

✅ **Rotate regularly** (create a new Key and delete the old one every 3–6 months)

✅ **Delete unused Keys promptly** (from the Security credentials page in the IAM Console)

---

## 👨‍🏫 A Word from Your Mentor: Credential Hygiene as Muscle Memory

What we did today looks simple — create a Key, save it in LastPass, done. But let me share why this "small thing" is actually a very big deal.

### Big Breaches Start with Small Mistakes

In the real world, the most common security incidents aren't sophisticated hacker attacks — they're basic credential leaks.

Every year, there are countless cases of developers accidentally pushing AWS Keys to a public GitHub repository. Within minutes, automated bots detect the exposed Key, and the account gets hijacked for crypto mining. The developer wakes up to an AWS bill of thousands — sometimes tens of thousands — of dollars.

The root cause almost always traces back to poor credential habits formed during the learning phase. At the time, it felt like "this is just a test account, who cares?" But once bad habits take hold, they follow you straight into your professional work.

### Being Careful Isn't Timid — It's Professional

There's a well-known saying in the security world: **Security isn't a product — it's a habit.**

The habits you're building today — saving Keys to a password manager immediately after creation, never sharing them casually, reviewing them periodically — these seemingly small actions will save you from a world of unnecessary trouble down the road.

Picture this: in a job interview, the interviewer asks, "How does your team manage cloud credentials?" Being able to confidently walk through a solid set of security practices is itself a demonstration of professional maturity.

### One Underlying Principle: Make Caution Instinctive

The highest level of security management isn't reminding yourself to "be careful" every time — it's making secure practices so automatic that they don't require conscious thought. Just like how you instinctively pat your pockets for your keys before leaving the house.

Starting today, every time you encounter any kind of Credential — not just AWS, but API Keys, SSH Keys, database passwords — follow the same routine: create → immediately save to your password manager → document the purpose → leave no temporary copies behind.

Do this enough times, and it becomes your security muscle memory.

---

## ✅ Completion Checklist

- [ ] **Located the Security credentials tab for your IAM User** — You know where to go to create an Access Key
- [ ] **Successfully created an Access Key** — Selected the CLI use case, confirmed, and completed creation
- [ ] **Saved the full Credential in LastPass** — Access Key ID in the Username field, Secret Access Key in the Password field, purpose and reminders documented in Notes
- [ ] **Deleted the temporary CSV download** — No plaintext Key files left on your machine
- [ ] **Understood the security ground rules** — You know that Keys must never appear in code, chat logs, or any insecure location

## 💡 Key Takeaways

- **An Access Key = Access Key ID + Secret Access Key** — they always come as a pair, and you need both
- **The Secret Access Key is shown only once** — save it immediately after creation
- **LastPass is the right place to store Credentials** — not sticky notes, text files, or code comments
- **Security is a habit, not a product** — start building good credential management habits now
- **You'll need this Key later** — for now, just keep it safe. We'll cover how to use it in upcoming lessons