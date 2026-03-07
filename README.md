# Creating an IAM User for Secure AWS Account Management

## 📋 What You'll Learn

In the previous lesson, you signed up for an AWS account and logged in with your Root Account (email). But in the real world, nobody uses the Root Account for day-to-day work — it's far too dangerous. Today we're going to create an IAM User, which is the account you'll actually use every time you log into AWS from now on.

By the end of this lesson, you will:

- Understand the basic layout of the AWS Console and its key concepts
- Know what IAM is and why it matters
- Have created your own IAM User
- Know how to reset your password if you ever forget it

## 🎯 Why Start Here?

I know you're probably itching to jump into the "real stuff" — deploy a website, call an AI model, spin up a database. Hold that thought. Let's get this out of the way first.

**Cloud computing is the gateway to an entirely new world.** As we covered last time, AWS lets you access enterprise-grade technology that used to cost hundreds of thousands of dollars — for under $10. That's an incredible door to walk through.

**But if you skip basic security, you're leaving that door wide open for the entire internet.**

Picture this: you're happily logged into AWS with your Root Account, exploring different services. One day you sign in on public Wi-Fi at a coffee shop, and someone intercepts your password. With your Root Account, a hacker can:

- Wipe out all your data and projects
- Run crypto miners on your account, racking up thousands of dollars in charges
- Even delete your entire AWS account

This isn't fear-mongering — it happens every single day.

**So before you start exploring everything AWS has to offer, we need to install the deadbolt first.** Creating an IAM User with proper permissions is your first line of defense. Fifteen minutes now can save you from incalculable damage down the road.

## 🔐 Why the Root Account Isn't for Daily Use

The short version: **the Root Account has unlimited power, and a leak means total catastrophe.**

The Root Account can delete your entire AWS account, change billing information, do literally anything. An IAM User, on the other hand, has controlled permissions — if its password is compromised, you can disable it immediately, and the blast radius stays manageable.

Think of it like the master combination to a bank vault (Root Account) versus an employee badge (IAM User). You wouldn't carry the vault combination around with you everywhere, would you?

**The industry standard:** Lock the Root Account away after setting up MFA, and do all your daily work through IAM Users.

## 📖 Step 1: Getting to Know the AWS Console

After logging in, you'll land on the Console Home page. Before we create the IAM User, take a minute to familiarize yourself with the key parts of this interface.

![01-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-1.png)

### The Search Bar at the Top

At the very top of the page, there's a search box — this is your primary way to find AWS services. AWS has **over 400 services**. Think of it like how Google has Gmail, Drive, Docs, Sheets, and more — AWS has its own lineup for compute, storage, databases, AI, and much more. You don't need to memorize where anything lives; just search for it.

### Top Right: Region

You'll see something like "United States (Ohio)" or "US East (N. Virginia)." This is your current **Region**.

What's a Region? Think of it as a cluster of data centers that AWS operates in a specific part of the world. There's one in the eastern US, one in the western US, one in Tokyo, one in Singapore, and so on.

**Why multiple Regions?** Disaster recovery and proximity. If a snowstorm knocks out data centers on the US East Coast, the West Coast keeps running and your business stays online. And if most of your users are in Asia, deploying to Tokyo or Singapore gives them a faster experience.

For learning purposes, any Region works, but I'd recommend **US East (N. Virginia)** — it has the most complete feature set and the most documentation.

### Top Right: Account Information

In the far upper-right corner, you'll find three key pieces of information:

- **Account alias** — a human-friendly name that's easier to remember than 12 digits
- **Account ID** — a 12-digit number that uniquely identifies your account
- **Current user** — right now, this shows your Root Account email

### Recently Visited

The center of the page shows the AWS services you've used recently, giving you quick access to jump back in.

## 📖 Step 2: Finding and Opening IAM

Now let's navigate to IAM — AWS's permission management hub.

![02-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-2.png)
Type "IAM" into the search bar at the top, and you'll see IAM - Manage access to AWS resources appear in the results. Click on it.

### What Exactly Is IAM?

IAM stands for **Identity and Access Management**.

- **Identity**: Who can log in? (users, roles)
- **Access**: What can they do once they're in? (permissions)
- **Management**: How do you control all of this?

In plain terms, IAM is AWS's bouncer and keycard system rolled into one — it decides who gets in the door and which rooms they can enter.

## 📖 Step 3: Navigating to the Users Menu

Once you're inside IAM, you'll see a sidebar menu on the left. Under the Access Management section, find and click Users.

![03-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-3.png)
This page lists all IAM Users in your account. If this is a brand-new account, it should be empty (or show only a user you created earlier).

Click the orange **Create user** button in the upper right to start creating your first IAM User.

## 📖 Step 4: Configuring User Details (The Most Important Step)

This is the most critical step in creating an IAM User. Pay close attention to these settings:

![04-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-4.png)

### User name

Enter your username. **Recommended format:** `` firstname.lastname ``, **all lowercase.**

Examples:

- john.doe
- san.zhang
- wei.wang

**Note:** No spaces allowed in usernames — use a dot (.) or hyphen (-) as a separator. This is the most common naming convention in enterprise environments, so start building the habit now.

### Provide user access to the AWS Management Console

**Check this box!**

This option controls whether the user can access the Console — the web interface you're looking at right now.

You're currently logged in with the Root Account (email) and viewing the Console. If you create an IAM User without checking this box, that user can only interact with AWS through code or the command line — no web interface.

We definitely want this checked — you'll be using the IAM User to log into this interface for your daily work.

### User type

You'll see two options:

- **Specify a user in Identity Center** — designed for enterprises managing large numbers of employees
- **I want to create an IAM user** — this is what we want

**Select "I want to create an IAM user."**

Identity Center is an enterprise-grade identity management solution built for companies with dozens or hundreds of employees. We don't need it for personal learning — IAM user is the right choice.

### Console password

You'll see two options:

- **Autogenerated password** — the system generates a random password (commonly used when admins provision accounts for employees)
- **Custom password** — you set your own password

**Choose "Custom password" and enter a strong password you can remember.**

Since this is your own account, setting your own password is more convenient. Make sure to save it in LastPass!

### Users must create a new password at next sign-in

**Leave this unchecked.**

This option forces the user to change their password on the next login. In a corporate setting, admins check this when provisioning accounts so employees can set their own password on first login.

But this is your own account — you just set your password, so there's no need to change it again.

Once everything is configured, click **Next** to proceed.

## 📖 Step 5: Setting Permissions

This step determines what your IAM User is allowed to do.

![05-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-5.png)

### How Permissions Work

In AWS, a **Permission** defines "what actions you can perform on what resources":

- **What resources**: Virtual machines (EC2), databases (RDS), storage (S3), AI services (Bedrock), or any other AWS resource
- **What actions**: Create, delete, modify, query, and so on

**A freshly created IAM User is an empty shell** — it has zero permissions and can't do anything. You need to attach a **Policy** to give it capabilities.

What's a Policy? A Policy is a bundle of permissions. For example, the "AdministratorAccess" Policy grants permission to perform any action on any resource.

### What to Do

1. Under **Permissions options**, select **Attach policies directly**
2. In the search box below, type "AdministratorAccess"
3. In the results, **check the box next to "AdministratorAccess"** (the type will show "AWS managed - job function")

**Why AdministratorAccess?**

AdministratorAccess grants the highest level of permissions — it can do almost everything. For personal learning and development, this is the most practical choice — you won't get stuck because of insufficient permissions.

**Important:** Even though AdministratorAccess is very powerful, it's still safer than the Root Account because it **cannot** delete the AWS account itself or change the billing method.

In a corporate environment, permissions are much more granular (e.g., ops can only manage servers, data analysts can only read from databases). But that's an advanced topic for another day.

Once you're done, click **Next** to continue.

## 📖 Step 6: Review and Create

This step lets you review all your settings before finalizing.

![06-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-6.png)
Verify the following:

- **User name**: The username you chose (e.g., john.doe)
- **Console password type**: Custom password
- **Require password reset**: No
- **Permissions summary**: AdministratorAccess

Once everything looks good, click the **Create user** button.

## 📖 Step 7: Save Your Login Credentials (Don't Skip This!)

After the user is created, you'll see a green success banner along with Console sign-in details.

![07-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-7.png)
**The information on this page is critical — save it immediately!**

You'll see:

- **Console sign-in URL**: A dedicated login link for your IAM User, formatted like `` https://123456789012.signin.aws.amazon.com/console ``
- **User name**: The username you just created (e.g., john.doe)
- **Console password**: The password you set (click "Show" to reveal it)

**Save all of this to LastPass right now!**

Create a **new** entry in LastPass (keep it separate from your Root Account):

- **Name**: AWS IAM User - john.doe (replace with your username)
- **URL**: Your Console sign-in URL
- **Username**: Your IAM username
- **Password**: The password you set
- **Notes**: This is my everyday work account with AdministratorAccess permissions

Once saved, click **Return to users list** to go back.

## 📖 Step 8: How to Reset a Forgotten Password

Finally, let's cover an important safety net: what to do if you forget your IAM User password.

![08-create-iam-user.png](./img/02-Create-IAM-User/02-Create-IAM-User-8.png)
In the Users list, click the username you just created (e.g., john.doe) to open the user detail page.

You'll see several tabs: Permissions, Groups, Tags, **Security credentials**, and Last Accessed.

Click the **Security credentials** tab, where you'll find:

- **Console sign-in**: Shows the login link and password status
- **Manage console access** button: Click here to reset the password

**If you forget your IAM User password:**

1. Log into AWS with the Root Account (email)
2. Go to IAM → Users → Click your username
3. Under the Security credentials tab, click "Manage console access"
4. Select "Enable console access" and set a new password

This is exactly why protecting your Root Account matters — it's your lifeline, the one thing that can bail you out when you're locked out of your IAM User.

## 👨‍🏫 A Word from Your Instructor: Build the Right Habits from Day One

You might be thinking: "I'm just learning — do I really need to bother with separate Root and IAM accounts? Wouldn't it be simpler to just use the Root Account?"

Let me explain why building good habits now makes all the difference.

### Habits Are Hard to Break

I've seen this story play out too many times: someone uses the Root Account during their student days because it's easier. They carry that habit into their first job — "it's always been fine." Then one day it isn't — a password leak, lost data, or worse, getting fired.

The people who build the right habits early? They follow security best practices at work without even thinking about it. They nail IAM questions in interviews. And they never get burned by a preventable security incident.

### This Is a Baseline Expectation in the Industry

At any reputable tech company, you'll be told on your very first day: never use the Root Account for daily work.

If an interviewer asks "How do you handle AWS account security?" and you can clearly explain the difference between Root and IAM accounts, why IAM Users matter, and how to configure permissions — that's going to impress them.

**Good habits cost nothing, but the payoff is enormous.**

## ✅ Completion Checklist

- [ ] Understand the basic layout of the AWS Console (search bar, Region, account info)
- [ ] Understand what IAM means (Identity and Access Management)
- [ ] Created an IAM User with the `` firstname.lastname `` naming format
- [ ] Assigned the AdministratorAccess policy to your IAM User
- [ ] Saved your IAM User login credentials to LastPass (stored separately from Root Account)
- [ ] Know how to use the Root Account to reset your IAM User password if needed

## 💡 Key Takeaways

- **AWS has 400+ services** — use the search bar at the top to find what you need; no memorization required
- **Regions are isolated data center clusters** — they provide disaster recovery and proximity-based performance; for learning, go with US East (N. Virginia)
- **IAM = Identity and Access Management** — AWS's access control system that governs who gets in and what they can do
- **IAM Users start as empty shells** — they need Policies attached before they can do anything
- **Username format:** `` firstname.lastname `` — the enterprise standard, all lowercase
- **Enable Console access** — otherwise the user can't see the web interface
- **Pick Custom password** — more convenient when the account is yours
- **Skip "Require password reset"** — you already set your own password
- **Choose AdministratorAccess** — the most practical permission setup for personal learning
- **The Root Account is your lifeline** — it can reset your IAM User password in an emergency

## 📚 Official Documentation

- [AWS Account Root User](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html) — What the Root User is and why you need to protect it
- [Creating an IAM User](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html) — The official guide to creating IAM Users
- [AdministratorAccess Policy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AdministratorAccess.html) — The admin permissions policy we used
- [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) — Enterprise-level security recommendations