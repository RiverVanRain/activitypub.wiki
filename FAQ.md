### User settings

Elgg user can enable ActivityPub tool in settings:

![User settings](https://github.com/user-attachments/assets/913266de-61ad-44ab-b930-8aade5a8b333)

For example, this Elgg user has Fediverse identifier **[developer@demo.wzm.me](https://demo.wzm.me/profile/developer)** and you can try to find it and follow via Fediverse.

![Mastodon](https://github.com/user-attachments/assets/c35c553c-a441-4cd4-bdfd-071530ee0bf8)


### Group settings

Like users, Group admins can enable ActivityPub tool in the Group settings.

For example, this Elgg group has Fediverse identifier **[activitypubgroup@demo.wzm.me](https://demo.wzm.me/groups/profile/165/activitypub-group)** and you can try to find it on Fediverse.

![Group settings](https://github.com/user-attachments/assets/41184efd-119e-4e41-ad3c-8b3364b82911)

Fediverse users must Follow (Join) the group to post to Group.

A new post to Group must mention the group, e.g. `@activitypubgroup@demo.wzm.me Hello group`

Once published, the new post will appear in Elgg and boosted by Group in Fediverse.


### Search on Fediverse

Plugin has aslo **Search form** to find Fediverse profiles and statuses via Elgg directly:

https://github.com/user-attachments/assets/51ea8ed7-ea70-4918-82ed-654ddf1bcef5

[source](https://mastodon.social/@elgg@indieweb.social/113801010494602887)

Go to `/activitypub/search` page to search the Fediverse.


### Why am I not receiving activities from remote users?

Go to **Basic configs** `/admin/plugin_settings/activitypub` :

- Be sure *Process incoming* option is enabled in **Inbox** section
- Change the *types* parameter to `include` in the **Server** section

### Author

**Nikolai Shcherbin**

* URL: [https://wzm.me](https://wzm.me)
* Telegram: [https://t.me/nik_o_las](https://t.me/nik_o_las)
* X: [https://x.com/RiverVanRain](https://x.com/RiverVanRain)
* Mastodon: [https://indieweb.social/@elgg](https://indieweb.social/@elgg)
* Elgg Community: [https://elgg.org/profile/rivervanrain](https://elgg.org/profile/rivervanrain)
* GitHub: [https://github.com/rivervanrain](https://github.com/rivervanrain)