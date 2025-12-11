![](https://i.imgur.com/waxVImv.png)
### [View all Roadmaps](https://github.com/nholuongut/all-roadmaps) &nbsp;&middot;&nbsp; [Best Practices](https://github.com/nholuongut/all-roadmaps/blob/main/public/best-practices/) &nbsp;&middot;&nbsp; [Questions](https://www.linkedin.com/in/nholuong/)
<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1000&color=F7931E&width=435&lines=Hello%2C+I'm+Nho+Luong🇻🇳🇻🇳🇻🇳🇻🇳🇻)](https://git.io/typing-svg)

# **About Me🇻**
- ✍️ Blogger
- ⚽ Football Player
- ♾️ DevOps Engineer
- ⭐ Open-source Contributor
- 😄 Pronouns: Mr. Nho Luong
- 📚 Lifelong Learner | Always exploring something new
- 📫 How to reach me: luongutnho@hotmail.com

# GCP IAM Analyzer

This tool is an all-in-one GCP IAM analyzer with helpful functions for working with roles and permissions.

## Table of Contents

- [Features](#features)
  - [Role Analysis](#role-analysis)
  - [Permissions Analysis](#permissions-analysis)
- [Usage](#usage)
- [Example](#example)
- [Feedback](#feedback)

## Features

There are two main types of features this tool offers: role analysis and permissions analysis. 

### Role Analysis

Currently supports up to 2 IAM roles to:

- Calculate the differences in permissions between the two. (`-d` flag)
- Which permissions the two roles share. (`-s` flag)
- Lists permissions for a given role or list of roles. (supports 1 + N roles). (`-l` flag)
- Or can do all of the above at once. (`-a` flag)

In order to determine what permissions a role has we need some type of role -> permission lookup. We have a roles database via a different project [gcp_iam_update_bot](https://github.com/nholuongut/gcp-iam-roles-update-bot) which keeps an up to date list of all GCP IAM roles and their permissions (refreshes every 12 hours).

Before any role analysis takes place the script will look for the `roles/` directory and prompt you to download it if it does not exist:

```bash
./gcp-iam-analyzer.py -d vpcaccess.admin vpcaccess.viewer
ERROR:"roles" folder does not exist. This is required for analysis.
Do you want to download the "roles" folder now? y/n
```

You update your local roles database at anytime via `./gcp-iam-analyzer.py -r`.

### Permissions Analysis

- Will calculate which IAM roles have N + 1 IAM permissions. This is useful if you'd like to know which roles share similar permissions. (`-p` flag)

## Usage

```bash
./gcp-iam-analyzer.py --help
usage: gcp-iam-analyzer.py [-h] [-d ROLES [ROLES ...]] [-s ROLES [ROLES ...]] [-a ROLES [ROLES ...]]
                           [-l ROLES [ROLES ...]] [-p PERM [PERM ...]] [-r]

Compares GCP IAM roles and outputs analysis.

optional arguments:
  -h, --help            show this help message and exit
  -d ROLES [ROLES ...], --diff ROLES [ROLES ...]
                        Compares roles and outputs the permissions difference.
  -s ROLES [ROLES ...], --shared ROLES [ROLES ...]
                        Compares roles and outputs the shared permissions.
  -a ROLES [ROLES ...], --all ROLES [ROLES ...]
                        Compares roles and outputs the differences and the shared permissins.
  -l ROLES [ROLES ...], --list ROLES [ROLES ...]
                        Lists permissions for role(s).
  -p PERM [PERM ...], --perm PERM [PERM ...]
                        Lists roles which contain a specific permission.
  -r, --refresh         Refreshes the local "roles" folder
```

## Example

Let's say we have a user in GCP that has the `vpcaccess.admin` role and you want to find out how many permissions they would "lose" if they were assigned the `vpcaccess.viewer` role.

```bash
./gcp-iam-analyzer.py -d vpcaccess.viewer vpcaccess.admin

Role "vpcaccess.viewer" differences:
'N/A'
Role "vpcaccess.admin" differences:
'vpcaccess.connectors.delete'
'vpcaccess.connectors.create'
'vpcaccess.connectors.use'
```

The above output shows that by assigning the `vpcaccess.viewer` role and removing the `vpcaccess.admin` role the user would lose:

```bash
'vpcaccess.connectors.create',
'vpcaccess.connectors.delete',
'vpcaccess.connectors.use'
 ```

![](https://i.imgur.com/waxVImv.png)
# I'm are always open to your feedback🚀
# **[Contact Me🇻]**
* [Name: Nho Luong]
* [Telegram](+84983630781)
* [WhatsApp](+84983630781)
* [PayPal.Me](https://www.paypal.com/paypalme/nholuongut)
* [Linkedin](https://www.linkedin.com/in/nholuong/)

![](https://i.imgur.com/waxVImv.png)
![](Donate.png)
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/nholuong)

# License🇻
* Nho Luong (c). All Rights Reserved.🌟