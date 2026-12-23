The cockpit and the workflow modules are separate applications, and the user should notice none of
that. One login, one address in the browser, and every part knows who is looking at it. This page
says how that works and what each part decides. How the code is checked for security bugs, and
what those checks found, is on the page [Security audit](Security-audit).

The library brings no login. The application writes it, in two security chains. The delivered
application `container` sends the browser to an OpenID Connect provider. In its profile `local` that
is the simulator of the repository, which shows a login form, and the users come from a directory
`container` fetches at startup. That is a demo. A deployment names its own identity provider, which
the section [Putting an identity provider in front of it](#putting-an-identity-provider-in-front-of-it)
describes.

1. [Logging in and the token](#logging-in-and-the-token)<br>
   What the cockpit issues, what is in it, and how long it lasts.
1. [Groups and how they grow](#groups-and-how-they-grow)<br>
   Where a user's groups come from, and what a workflow module adds to them.
1. [Reaching a workflow module](#reaching-a-workflow-module)<br>
   The proxy path, what travels with a request, and what the module has to do with it.
1. [Who sees which workflow module](#who-sees-which-workflow-module)<br>
   The list of modules a user interface loads its own parts from, and what it does not decide.
1. [Who sees which workflow](#who-sees-which-workflow)<br>
   The rule the delivered workflow list applies, and what a detail view answers.
1. [Who sees which user task](#who-sees-which-user-task)<br>
   The three lists, the exclusion rule, and what knowing an id buys.
1. [Who gets which live update](#who-gets-which-live-update)<br>
   Which browser hears about which change, and when new rights reach an open tab.
1. [What the cockpit trusts](#what-the-cockpit-trusts)<br>
   Who counts as a user, what is shared by all users of a task, and who acts like the BPMS API.
1. [Putting an identity provider in front of it](#putting-an-identity-provider-in-front-of-it)<br>
   The two beans to write, and what has to stay in them.
1. [A user directory for Keycloak or LDAP](#a-user-directory-for-keycloak-or-ldap)<br>
   The directories the cockpit brings, and how to switch one on.

## Logging in and the token

There is no login page of the cockpit's own. In the delivered application, a page without a login
sends the browser to the identity provider, and the answer after the login carries a cookie the
browser sends from then on. A request to the user interface's API without a login gets 401, so a
user interface sends the whole browser to the login. With the profile `basic-auth` the delivered
application asks for HTTP basic authentication instead, and the answer carries the same cookie.
Every login of an application ends in this cookie. The cookie
holds a JWT, signed with HMAC-SHA256 and the key `business-cockpit.jwt.hmacSHA256-base64`.

The token says who the user is and when they logged in. It carries neither their groups nor
fine-grained business permissions, and that is on purpose rather than an oversight. A cockpit and its workflow
modules need many small permissions rather than three roles, and permissions in a token travel in
every single request. Browsers and proxies cut a header off somewhere around two kilobytes, and they
disagree about where. So the token carries the identity, and what the user may do is worked out per
request.

The groups come from your user directory, the bean of type `UserDirectoryService`. On every
request the cockpit calls its `getUser` with the subject of the token and takes the groups from the
answer. So a group somebody loses in the directory is gone on their next request, not at their next
login. If the directory keeps a cache, it is gone once the cache expires.

The subject of the token is the name of the login. For a login by user name and password that is
the user name. For a login by OpenID Connect it is the claim Spring Security names the user by,
`sub` unless you set `user-name-attribute`. Your directory has to know the user by this id. A
request of a user the directory does not know goes on without groups, and the log warns about it
once a minute at most. Once the directory knew the user, its login is not renewed any more, see
[When a user leaves](#when-a-user-leaves). If `getUser` throws, the request fails and the log shows
the error.

Because `getUser` runs on every request, cache inside the directory when it asks a remote system
like an identity provider or LDAP. Without a cache, every HTTP request becomes a question to that
system. Hold a user with its groups for a few minutes: a group taken away is then gone after those
few minutes at most. The cockpit keeps no cache of its own, it belongs in the directory. The
directories the cockpit brings for Keycloak and LDAP cache on their own, until the next night, see
[A user directory for Keycloak or LDAP](#a-user-directory-for-keycloak-or-ldap).

The bean `userDetailsProvider` of the delivered application is a `JwtUserDetailsProvider`. It
reads the user of the request from what the cockpit already found: the id from the token, and the
groups, the name and the e-mail address from the directory's answer. Every application writes this
bean, because the library brings none, and nearly all of them write the same one.

A token of a version before 1.0 still carries the groups in the claim `authorities`. It stays
valid, so nobody is logged out by an update. The claim is not read, and a renewal drops it.

The cookie is `bc` by default, `HttpOnly` always, and the token in it lives twelve hours unless
`business-cockpit.jwt.cookie.expires-duration` says otherwise. While the user works, the login is
renewed: a request made when less than half of that time is left gets a new cookie, which lives the
full twelve hours again. The new token carries the same user and the same login time as the old
one.
The update stream of an open tab does not count as work, so a tab nobody looks at is logged out
after twelve hours.

A request may carry the cookie more than once. A browser keeps an old one when the path or the
domain of the cookie changed, and an HTTP client which keeps one store of cookies for all its users
adds the cookie of an earlier user. Cookies which are not valid any more are left out. If the valid
ones name the same user, the newest is used. If they name different users, the request counts as a
request without a login, so an API answers 401 and the log warns. An old cookie of another user in a
browser goes away by itself: it is never renewed, so it expires at most twelve hours later.

Renewal stops at `business-cockpit.jwt.cookie.max-login-duration`, seven days by default, counted
from the login. After that the user logs in again, even in the middle of work. This limit is there so
that a stolen cookie does not stay valid forever. Both values are ISO-8601 durations, and a value
the cockpit cannot read stops the start.

The cookie outlives the browser window on purpose: a link from an e-mail or a bookmark opens without
a second login.

The cookie is the only credential, and the cockpit has no CSRF token. Two things keep another site
from using the cookie of a user. Every GUI endpoint which changes something is PATCH, PUT or DELETE
with a JSON body, and a browser sends such a request to another site only after a CORS preflight,
which the cockpit does not answer. And the cookie is `SameSite=Lax` by default
(`business-cockpit.jwt.cookie.same-site`): a browser sends it when the user follows a link to the
cockpit, from an e-mail or after the login at the identity provider, but not with a request another
site starts in the background. `strict` leaves the cookie out of a followed link as well, so such a
link asks for a login first. `none` sends it everywhere and needs `secure: true`, otherwise the
start stops, because a browser drops such a cookie. A workflow module behind `/wm/**` keeps the same
rule for its own endpoints: nothing which changes something on GET or on a form POST.

`/logout` answers GET as well as POST. A link on another site can therefore log a user out. Nothing
is lost by it, and the user interface may log out by a plain link, so it stays this way.

`business-cockpit.jwt.cookie.secure` is `false` by default, so the cookie works on a developer's
machine without HTTPS. Set it to `true` for a deployment. A request which came over HTTPS gets a
secure cookie even without the key, so the browser never sends that login over plain HTTP. Over
plain HTTP the key alone decides. Behind a proxy which ends HTTPS, the cockpit sees HTTPS only if
it reads the forwarded headers of the proxy (`server.forward-headers-strategy`). Let it trust these
headers only from the proxy, see
[On Kubernetes](Connecting-a-workflow-module#on-kubernetes-serverforward-headers-strategy-native). If
`business-cockpit.application-uri` starts with `https://` and the cookie is not secure, every start
warns and shows the line to copy.

A deployment over HTTPS may name the cookie `__Host-bc` with `business-cockpit.jwt.cookie.name`. A
browser then takes the cookie only from this host, only over HTTPS and only for the whole site, so
no other host of the same domain can set or replace it. That needs `secure: true`, the path `/` and
no `domain`, and every workflow module which checks the login names the same cookie.

Without a configured signing key the application generates one for that start only. The key is
never written to the log: whoever has it can sign a login for any user, at the cockpit and at every
workflow module which checks the token with it. The warning shows how to create a key of your own,
for example with `openssl rand -base64 32`. Every restart without a key logs everybody out, and two
instances behind a load balancer never agree, so a deployment writes its key into its configuration
once. The key of the profile `local` and of the simulators is in the public sources, so it is for a
developer's machine only. The start warns about it, and about a key which is no Base64 or shorter
than 256 bits.

`/logout` clears the cookie and sends the browser to the start page. With a login at an OpenID
Connect provider, the logout ends the session at the provider as well, see
[Logging out at the provider](#logging-out-at-the-provider).

### When a user leaves

The cockpit renews its token by itself and asks no identity provider for it. What ends the login
of a user who leaves is the user directory. Once `getUser` does not find a user it found before, the
login is not renewed any more. It ends when the token expires, at most twelve hours later. The
token notes in the claim `known_to_directory` that the directory knew the user, at the login or at
a renewal. A user who is disabled in Keycloak counts as unknown. For LDAP a user counts as unknown
when its entry is gone, or no longer found below `user-search-base`. The LDAP directory reads no
attribute which marks a locked account, so remove the user, or move it out of `user-search-base`.

How fast this works depends on the cache of the directory, because the renewal uses the answer of
`getUser` which the request asked for anyway. The directories the cockpit brings keep a user for 14
hours and forget every user at 2 a.m. So they notice that a user is gone on the next day at the
latest, and the last token expires at most twelve hours later: with the defaults the login ends at
most 26 hours after the change, usually during the next day. Is that too slow for a user? Then
empty the cache with the actuator endpoint `userdirectorycache`, see
[A user directory for Keycloak or LDAP](#a-user-directory-for-keycloak-or-ldap). The login then ends
at most `expires-duration` later, twelve hours by default. Until it does, the token is valid at the cockpit
and at every workflow module which checks it. There is no list of single tokens which are not valid
any more. Only a new signing key ends all logins at once.

`business-cockpit.jwt.cookie.unknown-user-renewal` chooses what happens:

| Value | What it does |
|---|---|
| `refuse-if-known-before` | The default. The login is not renewed once the directory does not know the user any more. A user the directory never knew keeps the login as before |
| `refuse` | The login of a user the directory does not know is never renewed. If your directory knows nobody by the id of the login, every login ends after twelve hours |
| `allow` | Every login is renewed up to `max-login-duration`, whatever the directory says |

The default keeps an application running whose directory does not know its users yet, for example
because the directory and the login do not agree on the id. The log warns about every such user.
Once the directory knows the users, consider `refuse`.

## Groups and how they grow

A user's groups come from the user directory: whatever answers who a user is says which groups
they are in. In the demo profile that is the simulator, in a deployment it is your identity
provider. They are read on every request, see [Logging in and the token](#logging-in-and-the-token).
The directory answers the groups the user is assigned to, and nothing more.

Those groups are then widened, on every request as well. A workflow module may
report a group hierarchy while it registers, saying that one group stands for others:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      cockpit:
        group-hierarchy:
          TEAM_LEAD:
            - TEAM_MEMBER
            - ASSISTANT
```

A team lead therefore sees what a team member sees, without anybody putting them in that group. The
hierarchies of every registered workflow module are merged and followed through, so a chain of two
steps resolves as well. Because this happens per request, a workflow module which registers again
with a changed hierarchy changes what its users see right away, with no new login.

The widening lives in the security context of the request and nowhere else. It is never written
back into the token, so it costs no room in any header and it is gone once the request is
answered. The hierarchies themselves are held in memory: a registration puts the module's
hierarchy there, and after a restart the cockpit reads it back from the registrations it has
stored. A cockpit with several nodes stores a registration once, on the node which received it.
Every node watches the stored registrations in MongoDB, so the others learn the new hierarchy, and
a new or moved address of the module, within a second or two. On Azure Cosmos DB this takes as
long as its change stream needs to report a change.

Many companies will not allow the team lead example. A bank or an insurer asks that roles are
handed out in the identity provider alone, where they are reviewed, and not by the deployment of a
workflow module. The hierarchy is still worth having there, in another shape: as a mapping of
roles onto permissions.

A permission is technical. Access to an HTTP resource, or the right to work on one kind of user
task. Give it a name and say which roles hold it:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      cockpit:
        group-hierarchy:
          ACCOUNTING:
            - RELEASE_PAYMENT
          TEAM_LEAD:
            - RELEASE_PAYMENT
```

Anybody in `ACCOUNTING` or `TEAM_LEAD` now has `RELEASE_PAYMENT` among their groups. Report the
user task with `RELEASE_PAYMENT` as its candidate group and it reaches those users and nobody
else. Protect the REST controller behind it with `hasAuthority('RELEASE_PAYMENT')` and it asks for
the permission rather than naming a role. Letting a third role release payments is then a line of
configuration instead of a change of the code.

The cockpit puts the resolved groups into the security context as Spring Security authorities, so
`hasAuthority` works there as it stands. A workflow module builds a security context of its own,
which the next section describes. `GroupHierarchyResolver` of the module `support` is the class
which resolves groups with a hierarchy there.

Users often do not know why they may do something, or why not. A user interface can ask
`GET /gui/api/v1/app/current-user/group-hierarchy` and show it. The answer is about the user
signed in only: the groups the user directory gives them, and for each workflow module with a
hierarchy the entries of the groups they have. So for every group and permission the user sees
which group gives it, and whether that group comes from the organisation.

### A hierarchy which changes while the application runs

Usually the hierarchy is configuration. Sometimes it has to change while the application runs.
One example is a test environment in which a team works out its roles and their rights, and
copies the result into the configuration once it is done. Then the hierarchy comes from a bean
which implements `io.vanillabp.spi.cockpit.workflowmodules.WorkflowModuleGroupHierarchy`:

```java
@Component
public class TaxiRideGroupHierarchy implements WorkflowModuleGroupHierarchy {

  private volatile Map<String, Collection<String>> hierarchy = Map.of(
      "TEAM_LEAD", List.of("TEAM_MEMBER"));

  @Autowired
  private ApplicationEventPublisher events;

  @Override
  public String getWorkflowModuleId() {
    return "taxi-ride";
  }

  @Override
  public Map<String, Collection<String>> getGroupHierarchy() {
    return hierarchy;
  }

  public void change(Map<String, Collection<String>> newHierarchy) {
    hierarchy = Map.copyOf(newHierarchy);
    events.publishEvent(new WorkflowModuleGroupHierarchyChangedEvent("taxi-ride"));
  }

}
```

The adapter asks the bean when it registers the module at the cockpit. That happens once when the
application starts, and again for every `WorkflowModuleGroupHierarchyChangedEvent`. On Quarkus,
fire the event through `jakarta.enterprise.event.Event`. The cockpit uses the new hierarchy from the
next request on.

The module leaves out `group-hierarchy` then. The application does not start if a module has
the bean and the key, if two beans answer for one module, or if a bean answers for a module which
reports nothing to the cockpit. The message says which bean and which key it found.

If your module resolves the groups of its own requests with this hierarchy, ask the bean on every
request, for example in the group resolver you pass to `JwtAuthenticationTokenMapper`:

```java
new JwtAuthenticationTokenMapper(properties, userDirectoryService,
    groups -> GroupHierarchyResolver.resolveGroups(
        List.of(taxiRideGroupHierarchy.getGroupHierarchy()), groups));
```

On Quarkus the same goes into a bean of type `GroupResolver`:

```java
@ApplicationScoped
public class TaxiRideGroups implements GroupResolver {

  @Inject
  TaxiRideGroupHierarchy taxiRideGroupHierarchy;

  @Override
  public Collection<String> resolve(Collection<String> groups) {
    return GroupHierarchyResolver.resolveGroups(
        List.of(taxiRideGroupHierarchy.getGroupHierarchy()), groups);
  }

}
```

Neither the adapter nor the resolver keeps a copy, so there is no cache to clear after a change.

## Reaching a workflow module

Everything a workflow module serves reaches the browser through the cockpit. The cockpit opens a
path for each registered module, `/wm/<workflow-module-id>/**`, and the addresses the user interface
receives are already written that way. So the browser only ever talks to the cockpit's origin, and
the module's own address never reaches it.

The request is forwarded as it is. The cookie goes along, because a browser sends it to the cockpit
and the proxy strips only the headers which belong to a single hop. That is what carries the user
into the workflow module. The proxy passes on every cookie and the `Authorization` header.
The `X-Forwarded-*` headers are the exception. The proxy drops them unless the cockpit trusts the
address a request comes from, and trusting every address lets a client pass its own values to the
module. See
[The headers a module gets from the proxy](Connecting-a-workflow-module#the-headers-a-module-gets-from-the-proxy).

The cockpit checks first. A request below `/wm/` needs the login of the cockpit, the same cookie
the GUI API needs. Without it the cockpit answers 401 and does not forward the request, also with a
login by OpenID Connect. The user interface loads the manifest of a module with `fetch` and its
parts with `import()`, and neither can follow a redirect to the provider. A person who is not
logged in opens a page of the cockpit first, and that page sends them to the login.

The workflow module checks once more. The cockpit's check is a second wall, not a replacement:
the module behind the proxy reads the cookie, verifies the signature and builds its own security
context from it. Today that means the module needs the same HMAC key the cockpit signs
with, configured in the module and kept in step with the cockpit's. The token carries no groups, so
the module also needs a user directory of its own which knows the same users by the same ids. It is the weakest part of this
design, and it is the reason a module cannot simply be pointed at a different cockpit.

The module `support` does this check on both platforms, and both accept the same tokens. On Spring
Boot the module builds it from `PassiveJwtSecurityFilter` and `JwtAuthenticationTokenMapper`. On
Quarkus it comes with the dependency `business-cockpit-quarkus-support` and needs only the key and a
`UserDirectoryService`. See
[What a module takes from `support`](Connecting-a-workflow-module#what-a-module-takes-from-support).

Other ways of signing in are being worked on. The plan is to let the cockpit check tokens the way
Spring Boot does it with OAuth 2 and OpenID Connect: the token travels in the `Authorization`
header, and a workflow module verifies it without holding the key it was signed with. Which
release brings that is still open.

A module which checks nothing is reachable by everybody who can reach the cockpit, logged in or not,
whatever the lists show.

## Who sees which workflow module

The cockpit keeps a list of the workflow modules which registered with it. A user interface reads
it with `GET /gui/api/v1/workflow-module`, and one module with `GET /gui/api/v1/workflow-module/{id}`.
Both answer only the modules the user may see.

The list exists for the parts of a module which belong to no user task and no case. A form belongs
to its task, and a page to its case, so the user interface knows which module to ask. A button in
the header of the cockpit, or a page of a module with its entry in the menu, belongs to no task and
no case. So a user interface asks every module in the list for such parts, and only the modules in
the list. A module the user may not see adds nothing to the user interface, and the browser does
not even load its files for that. Which extension points a user interface has is up to the cockpit
an organisation generates. The blueprint
[`cockpit-header-extension`](https://github.com/vanillabp-blueprints/cockpit-header-extension-backend-springboot)
shows a workflow module with a button in the header.

The module decides who may see it, with one bean:

```java
public interface WorkflowModuleDetailsProvider {
    String getWorkflowModuleId();
    List<String> getAccessibleToGroups();
}
```

The cockpit adapter asks the bean when it registers the module, and the registration carries the
groups. A member of one of these groups sees the module. A module without such a bean, or with an
empty list, is seen by nobody. So every workflow module brings this bean. There is one bean per
module, and two beans for the same module stop the application from starting. The workflow module
may bring the bean itself, so the application does not have to know about it.

A module which names no group is called dangling. It is in nobody's list, and asking for it by its
id answers 404 to everybody. So a user interface loads none of its forms and pages. When the cockpit
stores such a registration, it logs a warning which names the module and the bean:

```
The workflow module 'loan-approval' registered without any group it is accessible to, so it is
hidden from every user and no user can load its forms. Add a bean which implements
WorkflowModuleDetailsProvider to the workflow module and name the groups in getAccessibleToGroups():
every candidate group of its user tasks and every group which may see its cases.
```

The warning shows once for each change of the registration. A module which registers again with
the same values at its next start does not log it again.

A cockpit of your own may want a view which shows dangling modules, for example a page for
administrators. Its controller returns a `WorkflowModuleVisibility` with
`includeDanglingWorkflowModules` set to `true`, or `WorkflowModuleVisibility.everyWorkflowModule()`,
which lets every module through. `null` counts as `false`, and so does the constructor which takes
only the groups. See
[Building a custom Business Cockpit](Building-a-custom-Business-Cockpit#the-controllers-you-write-yourself).

The dev shell simulator answers the list of modules by the same rule, so a test of a workflow
module can prove who sees it, see
[Which workflow modules a user sees](Developing-UI-components-locally#which-workflow-modules-a-user-sees).

The bean decides nothing else. It does not decide about the task list and the case list. Whether a
user sees a task or a case is decided for each of them, from what was reported about it, see the
next two sections. So a user who may not see a module may still see its tasks and cases. But a
user interface loads the forms and pages of a module only from the modules in the list. Such a
user finds the task and gets no form. So name every group which is a candidate of one of the
module's user tasks, and every group which sees one of its cases, in `getAccessibleToGroups`, or
let it stand for one of these groups in the group hierarchy of the module. A group for one feature,
like the members who may start a process from the header, is a role the module checks itself. The
blueprint `cockpit-header-extension-backend` keeps that role apart from the access group. The
bean does not protect the module either. The proxy path `/wm/<workflow-module-id>/` needs the login
of the cockpit, but it does not ask for the groups. So a user who is logged in and knows an address
of the module reaches it, and the module checks the request itself,
see [Reaching a workflow module](#reaching-a-workflow-module).

## Who sees which workflow

The library decides nothing here. It offers `AbstractWorkflowListGuiApiController`, which shapes the
answer and leaves open which cases go into it, and the delivered application answers it in its own
controller. A cockpit of your own writes that answer itself, which
[Building a custom Business Cockpit](Building-a-custom-Business-Cockpit) describes.

The rule the delivered application applies is this. A business case shows up for a user named in its
`accessibleToUsers` and for a member of a group named in its `accessibleToGroups`. The groups
counted are the ones from the section above, so the list follows the same widening as everything
else. A case which names neither is open to everybody. Both values are what your
`@WorkflowDetailsProvider` set, described on
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks).

Opening one case by its id follows the same rule. A case the user may not see is answered as
unknown, which is the same answer an id that was never reported gets, so the answer itself tells
nobody that the case exists.

Asking for the user tasks of a case is answered the same way first: no access to the case, no tasks.
The usual caller is the status site of a workflow, which shows what is open on the case right now,
either so the reader can pick a task up and work on it, or so they can see where the case stands.

Which of its tasks you then get is a second question, and the caller asks it with the query
parameter `llatcup`, short for "limit list according to current user's permissions". Sent as `true`,
and a missing value counts as `true`, the answer follows the same rule as the main task list:
assigned to me, me as a candidate, one of my groups as a candidate, admitting me, or addressed to
nobody, and no task which excludes me without admitting me. Sent as `false` that filter is left out
and the tasks of the case come back whoever they address. Whether the ones which have already ended
are among them is a third question, answered by `mode` in the request body, the same way as for
the main task list. `All` keeps them, `ClosedTasksOnly` shows only them, and the three open modes
leave them out. A request without `mode` gets `OpenTasksWithFollowUp`, so the ended tasks stay out.

## Who sees which user task

A user task shows up for the user it is assigned to, for a user named in its `candidateUsers`, for a
member of a group named in its `candidateGroups`, for a user named in its `admittedUsers`, and when
it names none of those at all. On top of that comes one rule which takes tasks away: a user named in
`excludedCandidateUsers` is no candidate for the task and does not see it. That is how four eyes are
enforced, and only the workflow module can fill it, because only it knows who did the previous step.

The assignee, the candidates and the excluded users are set by the report which creates the task in
the cockpit. A later report does not change them. Only the cockpit itself changes the assignee and
the candidate users afterwards, when somebody takes the task over or assigns it to somebody. So a
task does not leave a user's list because the workflow module reported it again with other names.
A task which names nobody at all is the exception. It is shown to everybody, so it takes the names
from the first later report which has some.
`admittedUsers` is different and is read from every report.

`admittedUsers` is the one of those four which says nothing about working on the task. A workflow
module writes it to let somebody reach a task although no work of theirs is waiting on it. Usually
they worked on the task earlier and want to read back what they entered. They keep it whatever
happened to their groups since, and they never had to be a candidate for it.

An admission is the stronger of the two. A user named in `admittedUsers` sees the task even when the
same task names them in `excludedCandidateUsers`. Four eyes do not suffer from that, for two
reasons. The first pair of eyes should never be handed the second task in the first place, so the
case hardly arises. And if the task did reach them, the security of your own workflow module keeps
the form shut. So the rule reads: the user is admitted, or the user is a candidate and not excluded.

What such a reader may then do is the module's question, not the cockpit's. The cockpit lists the
task and opens the module's form, and the form decides what it shows, down to showing nothing at
all. [Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks) says how a details
provider fills the list.

The delivered application offers that rule in three shapes, and the user interface uses all of them:

| Endpoint | What it holds |
|---|---|
| `/gui/api/v1` | The main list: assigned to me, mine as a candidate, my groups' tasks, the tasks admitting me, and the tasks nobody addressed |
| `/gui/api/v1/current-user` | Only what is mine personally, without the groups and without unaddressed tasks |
| `/gui/api/v1/user-roles` | The tasks my groups may take which are not already assigned to me |

Only the main list carries `admittedUsers`. The other two say what is addressed to somebody today
and what their groups may take, and a task somebody may merely read is neither.

All three are boundaries, not only ways of finding things. Asking for one task by its id is
answered by the rule of the list it hangs below, and so are marking as read, claiming, assigning
and setting a follow-up date. A task the list would not show is reported as unknown, which is the
answer an id that was never reported gets, and an action on such a task changes nothing. So the
narrow list has the narrow task page, and knowing an id buys nobody anything.

Counting follows the same rule. `POST /usertask/count` on each of the three base paths counts what
the list on that base path would show, and `POST /workflow/count` counts what the workflow list
shows. A count never includes a task or a case the user may not see.

A task which has ended is documentation of how it was completed. Claiming it, giving it back,
assigning it and unassigning it are refused with 409, and so is a list of ids which holds such a
task among the ones the user may see. Nothing is written then, not even for the open tasks of that
list. Marking as read still works, because it only changes how the list shows the row. The 404 comes
first: a task the user may not see gets 404, whether it ended or not.

Nobody can work on a task whose process instance is suspended, until the BPMS activates it again.
A task is suspended while its `suspendedAt` is set. Claiming it, giving it back, assigning it and
unassigning it are refused with 409, and so is a list of ids which holds such a task among the ones
the user may see. Nothing is written then, not even for the other tasks of that list. Setting the
follow-up date, writing the note and marking as read or unread still work, because they help the
users to organize their work and do not move the task on.

Only the assignee can give a task back. Giving back a task which another user claimed is refused
with 400, and so is a list of ids which holds such a task among the ones the user may see. Again
nothing is written, not even for the user's own tasks of that list. A task without an assignee can
be given back, and nothing changes.

An assign names a person the user directory knows. An id the directory does not know, or no id
at all, is refused with 400, and nothing is written. Removing a person is not checked, so a person
who left the directory can still be removed from the candidates. A task which addressed nobody and
got its only candidates from an assign still takes who sees it from the next report of the workflow
module which names somebody. The person of the assign is no candidate after that report.

The answers come in this order: 404 for a task the user may not see, 409 for a task which has
ended, 409 for a task which is suspended, then 400. Every 409 of claiming, giving back, assigning
and unassigning, and the 400, carry a plain text body which says why, and it names no user.

A form of a workflow module answers differently: it refuses an answer for a task another user
claimed with 409, see
[Connecting a workflow module](Connecting-a-workflow-module#what-a-module-takes-from-support). The
form meets a conflict between two users. Giving back somebody else's task is a request which cannot
work.

The note of a task or a case follows the same rule. Everybody who sees the entry may write its
note, change it and clear it, and nobody owns it. Once the entry has ended, the note can still be
read, and writing it is refused with 409.

The follow-up date of a task works like the note. There is one per task, not one per user.
Everybody who sees the task may set it, change it and clear it, and sees the date somebody else
set.

## What the GUI API answers when something goes wrong

Every answer of the GUI API with a text body says `text/plain`, and every answer below `/gui/api/`
carries the header `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`. The user
interface and the screens of the workflow modules below `/wm/` are not affected by the header.

A parameter of the wrong type, like `markAsRead=yes`, is answered with 400. The answer names the
parameter and does not repeat the value.

An unexpected error is answered with 500 and a fixed text which holds an error id. The message of
the error stays in the log of the cockpit, on the line with the same id. When a user reports a 500, ask
for the id and look for it in the log.

## How large a request may be

The GUI API reads a request body of at most 1 MB, and answers a larger one with 413. The key
`business-cockpit.gui-api.max-request-body-size` changes the limit, see
[Configuration](Configuration). The BPMS API is not affected, because a report can carry more
business data. Jackson reads a string of at most 10,000,000 characters from any JSON body.

The note of a task or a case holds at most 10,000 characters. A request which changes several
tasks or cases at once names at most 1,000 of them. Both are answered with 400 beyond that. One
setting of a user holds at most what fits into the body limit.

## Free data a user writes

The settings of a user, the notification configuration and the recipient configurations are free
JSON a user writes into the user's own document. The key `_class` is refused there with 400, as the
name of a setting and at any depth inside a value, because the database layer of the cockpit reads
that key as the Java type of a stored value.

A document written before this rule can still hold the key. The cockpit then logs a warning at
startup which names each such user and field. Remove the key in MongoDB, for example with an
`$unset` of the path in the collection `users`. Until then that one user gets no notifications,
and the notifications of all other users go on.

## Who gets which live update

Each open browser tab has its own live update stream. A change of a user task or a workflow reaches
a stream only if it concerns the person the stream was opened for. The rule is the rule of the lists
above. There is no second rule for the live updates.

An event in the stream is a wake-up call. It names the kind of entity, its id and what happened to
it, such as `INSERT` or `UPDATE`. It carries no title and no details. The browser answers it by
loading its list again, and that answer is checked like any other list request.

An event also says who made the change. `initiatorKind` is `USER` for a person, `SYSTEM` for the
workflow system and `COCKPIT` for the Business Cockpit itself, a job of the cockpit for example.
For a person, `initiator` holds their id. A page which shows one task or case uses it to tell the
user that somebody else changed what they are looking at: the kind is `USER` and the id is not
theirs. A change by the system or by the cockpit is not shown that way. A list still loads again
and marks the rows which changed, whoever made the change. If several changes of one entity arrive
at once, they name who made the latest.

Reading a task is not a change. When a user opens a task or marks it as read or unread, only that
user's read state changes. It says nothing about the task to anybody else, so no other stream gets
an event for it, and the reader is not recorded as the one who last changed the task.

A stream gets a change in two cases:

- One of its lists may show the entity. A stream starts with the widest view of its person: the main
  task list, and the workflows addressed to them. Every list which answers that person adds its own
  view. So a support team whose workflow list shows every case also hears about every case.
- The browser shows the entity already. The cockpit remembers which ids it has sent to the lists of
  a person. When a task is taken away from somebody, they may no longer see it, but their list still
  shows it. The wake-up call names an id the browser already has, and the list loads without the
  task. So the task leaves the list, and nothing new is told.

When a task moves from one person to another, both learn about it. One list drops it, the other one
shows it, and neither person has to reload the page.

A change which is about no single entity reaches every stream. The ping which keeps a stream open
is one of these.

The cockpit remembers at most `business-cockpit.gui-sse.max-known-ids-per-stream` ids per stream,
2,000 by default. A list request does not say which tab it comes from, so every tab of a person
remembers the ids of all their lists. When a tab goes over the limit, it forgets the older ids and
asks its lists to load again. A new stream asks its lists to load again as well, because it does
not know yet what they show. Such a request is an event with the type `RELOAD` and an empty id.

A stream ends when the token it was opened with expires. The browser then connects again, with the
cookie it has at that moment, and the new stream gets the rights of that login. If the user has
worked in the meantime, that cookie holds a renewed token and the new stream simply goes on. This
is how a new group or a substitute reaches an open tab without a new login: the new stream asks
the user directory again. Until the stream ends, it keeps the rights it started with. The
browser waits up to 15 seconds before it connects again, and the reload of the new stream catches
up on what happened in between.

## What the cockpit trusts

The cockpit decides who sees what, but some things it takes as given. This is intended, and it is
the part an operator has to secure outside the cockpit.

**Every account which the identity provider lets in is a user of the cockpit.** The cockpit has no
list of allowed users of its own. Every such user sees the user tasks which address nobody, the
business cases which name no user and no group, and the whole user directory when they search for
somebody to assign a task to. So restrict access at the identity provider: let in only the people
who should work in the cockpit, for example by a group or a role of the client there.

**The follow-up date of a task is one per task, like the note.** It is not one per user. Everybody
who sees the task may set it and sees the date somebody else set, see
[Who sees which user task](#who-sees-which-user-task). It is no private reminder.

**Whoever may write to the Kafka topics acts like the account of the BPMS API.** When reports
arrive over Kafka, the cockpit reads every message on its three topics as a report of a workflow
module, and checks no account. Whoever can write to one of these topics can create, change and end
user tasks and business cases, and register workflow modules, just like a module with the account
`bpms-api.username`. So protect the topics with Kafka ACLs: only the workflow modules may write to
them, and only the cockpit may read them. The keys are on
[Configuration](Configuration#what-the-cockpit-server-needs).

A title can also be read as the name of a template. Do not set a title from user input unchanged,
see [Templates](Templates#naming-a-template-from-your-code).

## Putting an identity provider in front of it

The delivered application logs a person in by OpenID Connect, at the simulator of the repository,
with a directory loaded at startup. That is meant for a demo, but the chain is the one a deployment
writes. Name your provider with the Spring Boot keys, and the chain works with it as it is:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          my-provider:
            client-id: business-cockpit
            client-secret: ${BC_CLIENT_SECRET}
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            scope: [ openid, profile ]
        provider:
          my-provider:
            issuer-uri: https://login.example.com/realms/business-cockpit
            user-name-attribute: preferred_username
```

The id of the user is the claim of `user-name-attribute`, `sub` if you leave it out. It becomes the
subject of the cockpit's token, so your user directory has to know the user by it. The cockpit's
own security is [Spring Security](https://spring.io/projects/spring-security), so whatever it can
talk to, the cockpit can talk to.

The library brings no security chain, so your application writes two. The module `container` is
the reference for both, in `GuiSecurityConfiguration` and `BpmsApiSecurityConfiguration`. Give them
the names `guiHttpSecurity` and `bpmsApiHttpSecurity`. The application starts without them, and on
every start the log names each one it does not find.

The chain of the user interface, with a login by OpenID Connect:

```java
@Bean
@Order(99)
public SecurityFilterChain guiHttpSecurity(
        final JwtSecurityContextRepository securityContextRepository,
        final JwtMapper<? extends JwtAuthenticationToken> jwtMapper,
        final ClientRegistrationRepository providers,
        final HttpSecurity http) throws Exception {

    // reads the JWT cookie on every following request; do not turn this into a bean, or
    // Spring Boot registers it a second time outside the security filter chain
    final var jwtSecurityFilter = new PassiveJwtSecurityFilter(
            applicationProperties.getJwt(), jwtMapper);
    // renews the cookie of a login which is in use; the update stream does not renew it
    final var jwtRenewalFilter = new JwtRenewalFilter(
            applicationProperties.getJwt(), jwtMapper,
            WebSecurityConfiguration.updatesRequestMatcher);
    // PKCE for a client with a secret too; Spring Authorization Server and the current
    // advice for OAuth ask for it
    final var authorizationRequests = new DefaultOAuth2AuthorizationRequestResolver(
            providers, OAuth2AuthorizationRequestRedirectFilter.DEFAULT_AUTHORIZATION_REQUEST_BASE_URI);
    authorizationRequests.setAuthorizationRequestCustomizer(
            OAuth2AuthorizationRequestCustomizers.withPkce());
    // writes the login into the cookie of the cockpit; see below why this is no
    // call of oauth2Login's securityContextRepository
    final var writeTheLoginIntoTheCookie = new ObjectPostProcessor<OAuth2LoginAuthenticationFilter>() {
        @Override
        public <O extends OAuth2LoginAuthenticationFilter> O postProcess(final O filter) {
            filter.setSecurityContextRepository(securityContextRepository);
            return filter;
        }
    };

    http
            .csrf(AbstractHttpConfigurer::disable)
            .cors(AbstractHttpConfigurer::disable)
            .anonymous(AbstractHttpConfigurer::disable)
            .authorizeHttpRequests(requests -> requests
                    // a request dispatched once more, see below
                    .dispatcherTypeMatchers(DispatcherType.ASYNC, DispatcherType.ERROR)
                    .permitAll()
                    .requestMatchers(
                            WebSecurityConfiguration.appInfoRequestMatcher,
                            WebSecurityConfiguration.currentUserRequestMatcher,
                            WebSecurityConfiguration.assetsRequestMatcher,
                            WebSecurityConfiguration.staticRequestMatcher)
                    .permitAll()
                    // the actuator is for operations, see "Emptying the cache at once"
                    .requestMatchers(PathPatternRequestMatcher.pathPattern("/actuator/**"))
                    .denyAll()
                    .anyRequest()
                    .authenticated())
            // a program gets 401, only a page is sent to the provider
            .exceptionHandling(exceptions -> exceptions
                    .defaultAuthenticationEntryPointFor(
                            new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED),
                            new OrRequestMatcher(
                                    PathPatternRequestMatcher.pathPattern("/gui/api/**"),
                                    WebSecurityConfiguration.workflowModulesProxyRequestMatcher)))
            .oauth2Login(login -> login
                    .authorizationEndpoint(endpoint -> endpoint
                            .authorizationRequestResolver(authorizationRequests))
                    .withObjectPostProcessor(writeTheLoginIntoTheCookie))
            .logout(logout -> logout
                    // see "Logging out at the provider" below
                    .logoutSuccessHandler(new LogoutAtTheProvider(applicationProperties.getJwt(), providers)))
            .addFilterAfter(jwtSecurityFilter, BasicAuthenticationFilter.class)
            .addFilterAfter(jwtRenewalFilter, PassiveJwtSecurityFilter.class);

    return http.build();

}
```

Five things have to stay. The four matchers stay permitted, because the application info, the
current user and the static files are asked for before anybody is logged in. The proxy path
`/wm/**` is not among them: it needs the login, and it gets 401 like the GUI API, because the user
interface loads the files of a module with `fetch` and `import()`, which cannot follow a redirect
to the provider.
A request of the dispatcher types `ASYNC` and `ERROR` is let through. The update stream answers from
another thread, and when the browser goes away, Tomcat dispatches the same request once more.
`PassiveJwtSecurityFilter` reads the cookie only once per request, so on that dispatch there is no
login, and the check would write an `AuthenticationCredentialsNotFoundException` into the log. The
first dispatch of the request passed the chain already.
`PassiveJwtSecurityFilter` stays, because it is what reads the cookie on every later request.
`JwtRenewalFilter` stays right behind it, because without it a login ends after
`expires-duration` even while somebody works. And
`JwtSecurityContextRepository` stays as the place the token is written, so the login ends in the
cookie the rest of the cockpit reads.

`oauth2Login(login -> login.securityContextRepository(..))` looks like the place to name the
repository, but it has no effect. While Spring Security builds the chain, it replaces that
repository with the one of the whole chain, which keeps the login in the HTTP session. The browser
notices nothing. But no cookie is written, so a workflow module behind the proxy does not know the
user, and the login is never renewed. The post processor above runs after the replacement. A login
by HTTP basic has no such trap: `httpBasic(basic -> basic.securityContextRepository(..))` works.

The answer 401 for the GUI API matters as much. A `fetch` of a user interface would follow a
redirect to the provider and fail there. With 401 the user interface knows that the login is gone
and sends the whole browser to it.

Take the matchers of `WebSecurityConfiguration` as they are, and do not widen one. The matcher of
the current user takes `/gui/api/v1/app/current-user` and nothing below it. Below it are the
settings of the user and where the rights of the user come from, and they need a login. A chain which opens
`/gui/api/v1/app/current-user/**` lets a request without a login through to the controller, and
only the controller still stops it.

The chain has no `securityMatcher`, so it takes every request no other chain takes. That is on
purpose. A request which no chain takes is not checked at all.

### Logging out at the provider

`/logout` has to end the session at the provider as well, not only the cookie of the cockpit. The
provider keeps a session of its own. Without its end, the next request after the logout goes to the
provider, the provider sees its session and sends the user back logged in, without a question.

So the logout uses the RP-initiated logout of OpenID Connect: the browser goes to the
`end_session_endpoint` of the provider, with `id_token_hint`, `client_id` and
`post_logout_redirect_uri`, the start page of the cockpit. The provider ends its session and sends
the browser back to the start page, which asks for a new login. The cockpit keeps nothing of the
provider after the login, so the ID token for the hint has to be kept somewhere. The module
`container` keeps it in a cookie of its own, `bc-id-token`, which is `HttpOnly` and has the path
`/logout`, so the browser sends it with the logout only. Its classes `KeepTheIdTokenForTheLogout`
and `LogoutAtTheProvider` do both halves; copy them. Spring Security's
`OidcClientInitiatedLogoutSuccessHandler` does not help here: it takes the ID token from the login
of the request, and that login is the cockpit's own token.

Spring reads the `end_session_endpoint` from the discovery document of the provider, so configure
the provider with `issuer-uri`. Without it, the logout ends the login in the cockpit only. The
provider sends the browser back only to an address it knows, so register the start page of the
cockpit as a post-logout redirect URI of the client at the provider.

The chain of the BPMS API, which the workflow modules report to:

```java
@Bean
@Order(1)
public SecurityFilterChain bpmsApiHttpSecurity(
        final HttpSecurity http) throws Exception {

    final var reportingUser = User.builder()
            .username(bpmsApiProperties.getUsername())
            .password(bpmsApiProperties.getPassword())
            .roles(BpmsApiAuthority.BPMS_API_ROLE)
            .build();

    return http
            .securityMatcher(PathPatternRequestMatcher.pathPattern("/bpms/api/**"))
            .csrf(AbstractHttpConfigurer::disable)
            .authorizeHttpRequests(requests -> requests.anyRequest().authenticated())
            .authenticationManager(new ProviderManager(new DaoAuthenticationProvider(
                    new InMemoryUserDetailsManager(reportingUser))))
            // a workflow module authenticates on every request, so nothing is kept
            .httpBasic(basic -> basic
                    .securityContextRepository(new NullSecurityContextRepository()))
            .build();

}
```

Two things matter here. The order is lower than the one of `guiHttpSecurity`, so this chain is asked
first for the paths it matches. And every caller gets the role `BPMS-API`, because the endpoints of
the BPMS API answer only a caller with the authority `ROLE_BPMS-API`. How the caller logs in is
yours to choose. The cockpit adapters of the workflow modules send HTTP basic.

You also bring your own directory. The beans answering who a user is and which groups they are in
are demo beans of `container`, active in the profile `local` only. An application without them has
no users at all. The main one is a `UserDirectoryService`. Do not mix it up with the
`userDetailsProvider`: that bean only says who is calling, the directory knows every user. If your
users live in Keycloak or in LDAP, the cockpit brings the `UserDirectoryService`, see the next
section.

## A user directory for Keycloak or LDAP

If your users and their groups live in a Keycloak realm or in an LDAP directory, you need not write
the `UserDirectoryService` yourself. The cockpit brings one for each. Choose it with one property:

```yaml
business-cockpit:
  user-directory:
    type: keycloak   # or ldap
```

Without `type` the cockpit brings no directory, and your application has its own. Do not keep a
directory of your own next to the one the cockpit brings. The start stops if you do, and it stops as
well if there is no directory at all. Each message says what to do.

The next start tells you every value the chosen directory still needs, all in one message, each with
a line to copy. So you can start with the property above and follow the messages.

Both directories keep a user with its groups for 14 hours, and they forget every user each night at
2 a.m., in the time zone of the server. So the directory is asked about once per user and day, and a
group given or taken away counts the next day at the latest. A user who is removed or disabled loses
the login the same way: once the directory does not find the user any more, the login is not
renewed, and it ends when its token expires. With the defaults that is at most 26 hours after the
change, see [When a user leaves](#when-a-user-leaves).

| Key | Default | What it does |
|---|---|---|
| `business-cockpit.user-directory.type` | none | `keycloak` or `ldap` |
| `business-cockpit.user-directory.cache-duration` | `PT14H` | How long a user is kept with its groups. `PT0S` asks the directory on every request |
| `business-cockpit.user-directory.cache-clear-cron` | `0 0 2 * * *` | When every user is forgotten, a cron expression of Spring with six fields. `-` switches this off |

A wrong value of these keys stops the start, and the message shows a line to copy.

### Emptying the cache at once

Sometimes a change has to count before the next night, for example a group taken away from somebody
who left. For this the cockpit has an actuator endpoint, `userdirectorycache`. A `DELETE` on it
forgets every user, and each user is read from the directory again at the next request:

```shell
curl -X DELETE https://cockpit.example.com/actuator/userdirectorycache
```

The answer is `204 No Content`, and the log says how many users were forgotten. The endpoint is
there only if your application has Spring Boot Actuator and exposes it. The cockpit does not bring
Actuator along:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, userdirectorycache
```

The GUI chain of `container` refuses `/actuator/**` to every user, so a user who is logged in
reaches no actuator endpoint. To let operations in, write a security chain of your own for
`/actuator/**` with an order below 99, the order of the GUI chain, for example with HTTP basic and a
user of its own:

```java
@Bean
@Order(50)
public SecurityFilterChain actuatorHttpSecurity(final HttpSecurity http) throws Exception {
    return http
            .securityMatcher(PathPatternRequestMatcher.pathPattern("/actuator/**"))
            .csrf(AbstractHttpConfigurer::disable)
            .authorizeHttpRequests(requests -> requests.anyRequest().hasRole("OPERATIONS"))
            .httpBasic(Customizer.withDefaults())
            .build();
}
```

A management port of its own, `management.server.port`, does not replace this chain. Spring Boot
runs the same security chains on that port, and a cookie is not bound to a port.

What both directories do with a question:

- `getUser` answers the user with its groups. A request of a user the directory does not know goes
  on without groups, and the login is not renewed any more if the directory knew the user before,
  see [When a user leaves](#when-a-user-leaves). That answer is cached as well.
- If Keycloak or LDAP cannot be reached or refuses the cockpit, `getUser` throws, and the request
  fails. The message says what to check. A failure is not cached, so the next request asks again.
- A search and the list of all users answer users without their groups. The cockpit reads only the
  ids from these lists, and a question per user would make a search slow. They are not cached.

### Keycloak

The directory reads the admin REST API of Keycloak. It needs no library: it logs in as a client of
the realm and reads the users with Spring's `RestClient`.

```yaml
business-cockpit:
  user-directory:
    type: keycloak
    keycloak:
      server-url: https://login.example.com
      realm: business-cockpit
      client-id: business-cockpit-directory
      client-secret: ${KEYCLOAK_DIRECTORY_SECRET}
```

The client in Keycloak needs three things:

1. "Client authentication" and "Service accounts roles" switched on. The cockpit logs in with the
   client credentials grant.
2. The role `view-users` of the client `realm-management` for its service account. Nothing more is
   needed, because the cockpit only reads.
3. The client scope `kc-admin-api` among its default client scopes. Newer releases of Keycloak
   accept a token at the admin REST API only if the token is meant for it, and this scope says so.
   Without it every request of the directory is refused with 401.

`business-cockpit.user-directory.keycloak.user-id` says which value of a Keycloak user is its id in
the cockpit. It has to be the value the
login names the user by, because that is the subject of the cockpit's token:

- `username`, the default: the user name, which is the claim `preferred_username`. Choose it when
  your login sets `user-name-attribute: preferred_username`. A workflow module usually names users
  this way, for example as the candidate users of a task.
- `id`: the internal id of Keycloak, which is the claim `sub`. Spring Security names a user by this
  claim if you configure nothing else.

The groups of a user are the names of the groups it is a direct member of. A user who is disabled
in Keycloak counts as unknown, so the login ends, see [When a user leaves](#when-a-user-leaves).

### LDAP

The directory reads with Spring LDAP. The cockpit does not bring Spring LDAP along, so nobody gets
it who does not use it. Add it to your application. The Spring Boot BOM names the version:

```xml
<dependency>
  <groupId>org.springframework.ldap</groupId>
  <artifactId>spring-ldap-core</artifactId>
</dependency>
```

```yaml
business-cockpit:
  user-directory:
    type: ldap
    ldap:
      url: ldaps://ldap.example.com:636
      base: dc=example,dc=com
      bind-dn: cn=cockpit,ou=services,dc=example,dc=com
      bind-password: ${LDAP_BIND_PASSWORD}
      user-search-base: ou=people
      group-search-base: ou=groups
```

Without `bind-dn` and `bind-password` the cockpit reads the directory anonymously.

A user is an entry of `user-object-class` below `user-search-base`. Its groups are the entries below
`group-search-base` which name the DN of the user in `group-member-attribute`. The name of each
group is the group the cockpit sees. A search for users looks at the id, the e-mail address and the
full name.

| Key | Default | What it is |
|---|---|---|
| `url` | none | The address of the directory |
| `base` | none | The DN every search starts below |
| `bind-dn`, `bind-password` | none | Who the cockpit logs in as |
| `user-search-base` | `base` | Where the users are, relative to `base` |
| `user-object-class` | `inetOrgPerson` | The object class every user has |
| `user-id-attribute` | `uid` | The id of a user, the name the login names it by |
| `email-attribute` | `mail` | The e-mail address |
| `first-name-attribute` | `givenName` | The first name |
| `last-name-attribute` | `sn` | The last name |
| `full-name-attribute` | `cn` | The full name, shown when there is no last name |
| `group-search-base` | `base` | Where the groups are, relative to `base` |
| `group-member-attribute` | `member` | The attribute of a group which holds a member's DN |
| `group-name-attribute` | `cn` | The name of a group |

Every key sits below `business-cockpit.user-directory.ldap`. The defaults fit OpenLDAP with users
of `inetOrgPerson` and groups of `groupOfNames`. For groups of `groupOfUniqueNames` set
`group-member-attribute` to `uniqueMember`. For Active Directory set `user-object-class` to `user`
and `user-id-attribute` to `sAMAccountName`.
