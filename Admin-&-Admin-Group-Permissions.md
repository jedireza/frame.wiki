The goal of this page is to explain how the `Admin` and `AdminGroup` permission features work.

#### AdminGroups

Out-of-the-box `frame` just has one AdminGroup: "Root." Root is the name of the AdminGroup that the User, root, is a member of. The best way to wrap your head around this is to `npm run setup`, then using a MongoDB GUI like [RoboMongo](http://robomongo.org/) to check out stuff.

You will likely want to create other AdminGroups in addition to the all-powerful Root group, e.g., Sales, Dev_Ops, Customer_Support, etc.

### How-To Define Permissions

Both the `Admin` and the `AdminGroup` schemas have a field called `permissions`. These fields are just simple objects where the keys are the permission slug and the value is a boolean representing whether that permission is granted or not.

__Define an Admin's permissions at `/api/admins/:id/permissions` with a PUT request.__

__Define an AdminGroup's permissions at `/api/admin-groups/:id/permissions` with a PUT request.__

`frame` doesn't come with any out-of-the-box permissions. You word the permissions however you want, and use them however you want in your business logic!

### Why is permission definable for both Admin and AdminGroup?

There will likely be cases where you'll need to grant one-off privileges to an individual User.

The permissions defined for an Admin is per User.

Permissions defined for AdminGroups are for groups of Admins!

You can bunch a group of Admins into an AdminGroup, and they'll receive all the permissions that you've defined for that AdminGroup. It's a way to blast Admins with permissions, by way of speaking.

### For Example...

If you were building a Twitter-esque service, and you needed to define permissions for the Sales team, here's how it could look like:

```js
{
    "_id": "sales",
    "name": "Sales",
    "permissions": {
        "ACCESS_SALES_REPORTS": true,
        "ACCESS_ROLODEX": true
    }
}
```
Really generic permissions that would be ridiculous if the sales people couldn't access, but also not permissions you want to give to every Admin at Twidder.

But if you need fine-grained permission control, define it for a specific person. Here's an hypothetical example of Twitter's SVP of Sales, Jordan Smith's, permissions (not real person):

```js
{
    "_id" : ObjectId("123123123123123123"),
    "groups" : {
        "sales" : "Sales",
        "svps" : "SVPs"
    },
    "permissions": {
        "ACCESS_B2B_PARTNERS_LIST": true,
        "ACCESS_SALES_DEPT_BUDGET": true
    }
    "name" : {
        "first" : "Jordan",
        "last" : "Smith"
    },
    "timeCreated" : ISODate("142536142536142536142536"),
    "user" : {
        "id" : "456456456456456456456456",
        "name" : "crzyaznb0i"
    }
}
```

You just defined fine-grained permissions for Jordan Smith. No one else in the Sales or SVPs AdminGroups has those privileges.

__Do Admin-specific permissions override AdminGroup permissions?__ Yes!

### Checking for Group Membership

The instance method `Admin#isMemberOf(groupId)` is available to you on the request object:

```js
var credentials = request.auth.credentials;
if (credentials.roles.admin.isMemberOf('root')) {
    // yes, is a member of the 'Root' group
}
```


### Checking for Permission

The instance method `Admin#hasPermissionTo(SOME_PERMISSION)` is available to you during request logic. You can use this to check if a member is permitted to do something by permission name.

We first check if any of the Admin's group memberships permit this and then we check if that Admin has a specific rule set for the permission. This allows us to define granular permissions at the Admin level that override the group's permissions (either true or false).

```js
var credentials = request.auth.credentials;
if (credentials.roles.admin.hasPermissionTo('VIEW_ROLODEX')) {
    // yes, you can view rolodex
}
else {
    // no, you can't view rolodex
}
```

### Can I apply this AdminGroup concept to Accounts... like AccountGroups or something

Sure. Your project might benefit by extending Accounts with an AccountGroup model. For example, if I built a message board or wiki and I wanted some Accounts to moderate other Accounts or change site content... groups would be the perfect solution. It would be a huge overkill to create a new role (and schema) for a Moderator, which is like an Account in every way, only differing by a permission.

### Related Reading

You should also familiarize yourself with the concepts of [Users, Roles & Groups](https://github.com/jedireza/frame/wiki/Users,-Roles-&-Groups).

### Use the Force

I hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.