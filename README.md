# forum

![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)
![Status](https://img.shields.io/badge/status-archived-lightgrey)

A message-board module from a custom PHP MVC framework ("ATK") from the mid-2010s (last updated 2016). It provided member forums across multiple sites, with per-site access control and moderator tools.

> **Archived reference code.** This repository holds the forum controller and its model only. The framework base class (`atk_controller`), the Smarty templates and the database layer it depends on are not included, so it will not run on its own.

## What it does

- **Category index** with post and reply counts and the most recent activity per category
- **Paginated threads and replies**
- **Create, edit and delete** threads and replies
- **Moderation**: lock / unlock, sticky / unsticky, report a post
- **Per-site access levels**: each category belongs to a site and carries a minimum access level, checked by `secure_check()` before a page renders
- **Error logging** to email or file through a small `log()` helper

## Files

| File | Role |
| --- | --- |
| `forum.php` | Controller (`forum extends atk_controller`). Each public method is a route: `index`, `cat`, `post`, plus the create, edit and moderation actions. Assigns data to Smarty views such as `forum/forum-index.tpl` and `forum/forum-category.tpl`. |
| `forum.class.php` | Model (`atkforum`). Category and thread queries, pagination, CRUD, moderation flags and the access check. |

## How it fits together

```
request ──▶ forum::{action}($controllervar, $action, $querystring, $urivar)
              │
              ├─ include ATK/forum.class.php ──▶ new atkforum()
              │       └─ catInfo / catPosts / postDataNew / createThread / lock …
              │
              └─ $this->view(...)  →  $this->assign(...)  →  $this->display()
                     (Smarty header, page template, footer)
```

## Tech

PHP 5, Smarty templates, MySQL, Bootstrap 3 (glyphicons via CDN).

## Status

Not maintained. Kept as a record of earlier work; there are no plans to extract the framework pieces it needs.
