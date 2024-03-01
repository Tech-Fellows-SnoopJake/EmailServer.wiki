---
> **"Those who cannot remember the past are condemned to repeat it."**  
> _- George Santayana_
---

# Why did we spend so much time documenting?

Documentation is **very important** to us, we believe it to be the bridge that lets newcomers better integrate into a project, and existing members of a team can still draw benefit from a well written and structured documentation (we cannot rely on memory alone!).

Taking this into account, we decided that we wanted to invest a good slice of time to this objective, and whenever possible **`intertwine the documentation  with all aspects of the development process`**.


# The Tools

There are as many tools as fish on the sea, but you can't use them all. 

At the start of this process, we thought of implementing these tools:

- GitHub Actions + gh-pages (to automatize the deployment and generation of our documentation in GitHub Pages)
- GitHub Wiki (our center of knowledge)
- Docosaurus (to showcase the documentation and talk about it)
- ~Sphinx (to generate django documentation)~
- ~StoryBook (to make **interactive** frontend documentation of the components)~
- Linters (to safeguard the good programming practices while developing)

Sadly, due to time constrains we were not able to implement `StoryBooks`, and we could not debug in time the problems that we had with `Sphinx` to include it into our final deliver.

## Automated Docosaurus with GitHub Actions+Pages

Available at [our github pages](https://tech-fellows-snoopjake.github.io/EmailServer/EmailFrontend/SnoopJakeFrontEndDocs/).

<p align="center">
  <a href="https://tech-fellows-snoopjake.github.io/EmailServer/EmailFrontend/SnoopJakeFrontEndDocs/">
    <img src="https://github.com/Tech-Fellows-SnoopJake/EmailServer/assets/49454068/533a7ff9-a3ea-42bf-bf50-2229af7521d6" width="35%" />
  </a>
</p>


It hosts our FrontEnd Components.

## Persistence (Our Database Schema)

Due to the simplicity of the relationships and the limited scope of the applications, we didn't need a complicated persistance. We also did not need a complex data model. Our  `Schema Diagram` is shown below, as obtained through the `Django Migrations` :

![schema diagram](https://github.com/Tech-Fellows-SnoopJake/EmailServer/blob/jfra_develop_branch/EmailBackend/schema_diagram.png)

## Data Dictionary

Likewise, the data dictionary is very simple:

### User
- **Description**: Represents a user in the system.
- **Columns**:
  - `id`: Primary Key, Auto-incremented integer.
  - `username`: CharField. The username of the user, unique, and limited to 30 characters.
  - `password`: CharField. The password of the user, limited to 30 characters.
  - `created_at`: DateTimeField. The timestamp when the user was created.

### Folder
- **Description**: Represents a folder owned by a user to organize emails.
- **Columns**:
  - `id`: Primary Key, Auto-incremented integer.
  - `name`: CharField. The name of the folder, limited to 50 characters.
  - `user_id`: Foreign Key to the `User` table, CASCADE on deletion.

### Email
- **Description**: Represents an email message.
- **Columns**:
  - `id`: Primary Key, Auto-incremented integer.
  - `user_id`: Foreign Key to the `User` table, CASCADE on deletion.
  - `receiver`: EmailField. The email address of the receiver.
  - `sender`: EmailField. The email address of the sender.
  - `subject`: CharField. The subject of the email, limited to 50 characters.
  - `body`: TextField. The body of the email.
  - `folder_id`: Foreign Key to the `Folder` table, SET_NULL on deletion, NULLable.


## Sphinx (BackEnd)

**Our code is documented through the usage of `DOCSTRINGS`**, following the recommendations of [`PEP 257`](https://peps.python.org/pep-0257/)




# The Practices

> **"Give a skilled artisan poor tools, and they may struggle; give them excellent tools, and they will produce masterpieces. It's not just the tool or the artisan, but the harmony between the two that creates true excellence."**  

Tools are important, but they sure are not everything. The skill of a programmer shows on their good practices and methodologies.

## Python good practices

[The PEPS](https://peps.python.org/) are Python's most commongly used standards for good practices, and they are subject to constant community scrutiny. For this project (and with the help of  [PyLint](https://code.visualstudio.com/docs/python/linting)Pylint in `VSCode`) we aimed to primarily follow these two PEPs:

1. [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
2. [PEP 257 – Docstring Conventions](https://peps.python.org/pep-0257/)

The `PEP 257`, that governs Docstrings, takes special importance when you realize that making good `DOCSTRINGS` allows you to export your documentation with automated tools.

## AirBnB React Guidelines

Unlike Python, there are many different guidelines for `typescript` and `react`. This makes the choice of picking one to be very difficult and prone to personal preference. 

We, as a team, are honestly more kinda like `backend guys` than frontend. So we struggled to take a side on this.

In the end, we went with [The Airbnb React/JSX Style guide](https://airbnb.io/javascript/react/) and we tried to follow it to the best of our capacity while we also leaned heavily into the ESLint with Plugins.

