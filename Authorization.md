"Authorization" is how we will determine access levels for data and content within the system.

# Overall strategy

All interaction with data in Concerto 2 is performed through HTTP requests. HTTP requests might not be authenticated, in which case the data that may be read or modified will be very limited. To gain more access to the system, requests may be authenticated, in which case additional privileges may be granted depending on the accessor type (user, screen, or API), and the accessor's connections to the data they are accessing (group member, feed moderator, etc.). See [[authentication]] for more information.

For each of the following types of data, we will want to specify a clear set of rules so that no matter what controller and action is used to access the data, privileges will be consistent.

* Rows in the database themselves, and their general existence
* The particular fields within each row

# Access (draft)

We will define authorization on a model-by-model basis. For convenience, we'll consider some join tables to simply be properties of the tables they connect.

(So far we only cover the core CMS: user data, content, and feeds. Eventually, policies must be developed for all data, but let's focus on these first.)

## Users

* **Public access:** the first and last name of a user may be seen by anyone who can view a piece of data owned by the user. For example, if a piece of content is available publicly (by non-authenticated users), then no log-on is required to see the author's name. 
* **Access by other users:** logged on users may view a user's profile page, which will include their name and associated data (group memberships, submitted content that is accessible to the accessor, etc.). No one besides the super user will be able to view a list of all the users. E-mail addresses are still private.
* **Private access:** users may see and edit all data about themselves. However, password resets and e-mail address changes will involve e-mail verification. Password changes will require password re-entry for verification.
* **Super user access:** system administrators may see and edit all data about a user, excluding the password. E-mail changes need not be verified. System administrators may initiate a password reset, but that process must be completed by the user: the administrator may not choose the user's password at any time.
* **User creation:** a system configuration object will determine whether sign-up is open to all comers, or whether users must be invited/approved (this procedure is not yet fleshed out).

In development on the Rubenstein branch, the `is_super_user` boolean field may be set to true for users to grant them administrative privileges, which grant the ability to elevate permissions and read and write all data in the system. It is not yet determined whether these privileges will apply always, or only after a "sudo" feature is activated.

An important system requirement is that on installation, the installer may easily achieve the necessary privileges to configure the system. Similarly, if the administrator ever gets locked out, there must be a procedure to regain control of the system.

_I think super users should be renamed to admin users, and the boolean to `is_admin`.  It's consistent with our Concerto 1 naming and also the broader suite of applications we develop. --BAM_

_I renamed it to super users because of the fact that we got confused between system admins and group admins (which is what we called them sometimes ... instead of leaders).  This is a trivial change that definitely clears up confusion in my opinion. --Rubenstein_

## Groups

Access to basic group data should be fairly straightforward.

* Group membership rosters will only be available to group members.
* The group's ownership of public feeds and public screens should be freely viewable.
* The `is_public` field is in development on the Rubenstien branch (no idea what that does).

Group membership information (at least in the Rubenstein branch) includes two data fields: `is_admin` and `is_moderator`.

* **Administrators** may edit all group information, and add or remove members, moderators, and other admins. Admins may revoke the adminship of themselves or other group members, so they should be a trusted subset of group members.
* **Moderators** may approve and reject content (including rejection of already-approved content) submitted to their feed.
* **Regular members** do not perform a particular role within a group. They exist for organizational purposes, and so that users who are members of organizations with private content but are not entrusted to edit that content may still browse the content, and lookup details about contents posted on private screens.

_I don't understand how a group could be private or public.  The `is_public` field makes no sense to me.  I'm also not sold on the concept of Regular members.  I don't think we gain any value from adding this membership class to the system except for bloating us to look more and more like a full-fledged CMS and less of a lean signage system. The simpler groups are the less people have to understand about them.  I'd revisit this discussion later if we had users felt strongly that they needed this level of security/privacy, but I've seen 0 use cases for this in the wild. --BAM_

_I am fine with removing the `is_public` from there.  I thought this would be a group where people could invite themselves (i.e. E-club, to see e-club announcements) but it bloats the system too much.  Let me just say something about "regular" members: The reason we have them is because content on private feeds can only be seen by group members.  Therefore to browse a private feed, you need to be a member of the group (admin, moderator, or regular).  Also, I feel very very strongly that we need this sort of functionality in the system.  It was one of the selling points of Concerto 2 from the start. --Rubenstein_

_I think we're all on-board with what were called Private or Restricted feeds in Concerto 1, it's just become a question of clarifying what we mean by public and private and other fuzzy terms. Removing the public designation should simplify things here a bit. --August_

## Feeds

**Public feeds** have the following behavior:

* Anyone can view general information about the feed, including the name of the group that controls it, regardless of the public/private status of the group.
* Anyone can see a list of all content which is approved on the feed (including expired content)
* Only admins and moderators of the group that owns the feed may see the list of pending and rejected content
* Anyone may submit new content (if not submitted by a group moderator/admin, it must be moderated before becoming active on the feed)

**Private feeds**, however, are somewhat more restricted:

* Only members of the owning group may browse the feed and view its general information
* Only screens controlled by the same group may subscribe to the feed and access its contents
* Only admins and moderators of the group that owns the feed may see the list of pending and rejected content
* Only group members may submit new content (if not submitted by a group moderator/admin, it must be moderated before becoming active on the feed)

_I think there is a valid use case for what Concerto 1 calls "restricted" feeds, where a feed needs to be open for anyone to subscribe but only a few can submit to it.  Examples include feeds where an "authoritative source" for information is important, like a Public Safety feed, or a feed who's content is automatically populated and therefore never moderated.  Perhaps we decompose public and private into public/private submittable and public/private subscribable --BAM_

_Brian has a good point.  I say we should change `is_read_only` as it stands now in the schema to `is_restricted`.  The way that it would work is that public feeds can be seen by anyone and private feeds can only be seen by group members.  The restricted feeds can only allow submission from group members and "open" feeds allow submissions from anyone.  Maybe we should just collapse this into one integer test (OPEN = 1, RESTRICTED = 2, PRIVATE = 3) but I am open for suggestions on that.  I think whatever plugins we have, we should NEVER populate them automatically.  If a plugin wants to submit content to a feed, they have to go through the workflow like every other user (therefore access checking along the way).  Let's make the workflow standardized for everything we do and not try to hack around it. --Rubenstein_

_Agreed. To clarify things and be more Rails-y, would it make more sense to just have 3 boolean fields - is_open, is_restricted, and is private? Brian rightly points out that the "magic integer" confused many people in Concerto 1. --August_

## Content
*Yes, will need to work on consistency with whatever happens with public/private feeds.*

Content with the `is_public` field set to true is considered public. All other content is considered private.

Any logged-in member may submit content, and choose to make it public or private. However, if they mark their content as public, they will be unable to submit it to private feeds. Note that only members of the group that owns a private feed may submit to that feed, so most users will not be submitting private content).

Anyone may access public content after it has been approved on one or more feeds. This includes the content's general metadata (such as the title and owner), the content (image, text, or what have you), and the list of public feeds on which it is approved.

Private content is accessible to its creator, and, once it has been approved on one or more feeds, to members of any private groups that own feeds to which the content was submitted.

_I think the publicity of content should be inherited from the feeds it's submitted it.  If a piece of content appears on >1 publicly viewable feeds it is public.  How would a `is_public` field manifest in the UI?  Wouldn't it confused content owners to choose "is this public content" first before seeing what the available feeds are?  I don't know if the average user cares enough to make an extra choice. --BAM_

_The `is_public` on the content was a denormalization to make the check very fast what content is public (therefore browsable on the concerto wall) and what is not.  I don't care how we handle this in the UI but if a piece of content has been accepted on a public feed, this field should change to public.  Maybe it starts out as private and we warn the user that if they are submitting to a public feed, it will become public.  But the field needs to be there to make the queries faster and not join on every content fetch. --Rubenstein_

_If we retrieve most of our content by what feed it's in, will there really be many cases where the join to feeds would be an extraneous one? I'm all for efficiency in this case, but maybe what we're taking trouble to denormalize for almost never happens. --August_

# Implementation

This is a big question. Currently, we are in the process of evaluating appropriate technology to handle the dynamic roles that exist in Concerto. Technologies under consideration include:

* ActiveRecord's new "roles" feature (this will likely be too limited)
* can_can, a widely used authorization tool which stores role-based information in a central file
* Authenticates Access, a rails 2.x solution developed by some of the current Concerto 2 developers (would need to be updated)
* A custom solution involving passing authenticated accessor information to the model along with each request to manipulate data

The following general behavior may act as a starting point:

1. If a view displays information from the database, it must run a check to ensure that the current accessor has permission to view that piece of data before displaying it, and hide it otherwise.
2. If a view displays a link to show more detail about a piece of data, the view should check that the accessor has permission to view those details before providing a link. Similarly, if a view displays a link to edit an object, it should check that the accessor has permssion to write all or some of the fields of that object before displaying the link.
3. If a controller recieves a form submission for which the accessor is not authorized, an exception should immediately be thrown, either from the controller or the model. Rails must be configured to catch such exceptions and render an appropriate access error.