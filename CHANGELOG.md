# Changelog

What changed in each kubelatch release, newest first, written for the people who run it. The same notes, also in Spanish, are at https://docs.kubelatch.com/releases/. Only the latest release is supported.

## 0.70.0 (2027-01-01)

### Before you upgrade

- The server no longer starts with an encryption key whose 32 bytes are all the same, such as the one that the local tutorial had, nor with a `GITHUB_WEBHOOK_SECRET` under 16 characters. Look at both before you update: [how to change the key](https://docs.kubelatch.com/operate/upgrade/#the-key-leaked).
- The bootstrap manifest changed: [apply it again](https://docs.kubelatch.com/operate/clusters/#update-the-bootstrap) on every managed cluster. Until then it works as before, and its page asks for it. Wherever you applied the [hardening](https://docs.kubelatch.com/operate/clusters/#harden-the-cluster-optional) policy, apply it again too.
- Look at two figures first. Each replica opens up to 7 connections more to Postgres: [see that it allows them](https://docs.kubelatch.com/operate/upgrade/#postgres-settings). And [how many requests can be open at once](https://docs.kubelatch.com/concepts/request/#how-many-requests-an-account-can-have-open) follows the server's memory: 64 for each account, and 448 that they share, with 512 MiB. Controllers that watch several clusters may need more.
- This release changes the database. Going back to the version before means restoring the backup taken before upgrading ([Upgrade kubelatch](https://docs.kubelatch.com/operate/upgrade/#upgrade-kubelatch)).
- More counts as privileged, and stops if it lasts over 8 hours or comes from a group, environment or label: writing what Argo CD or Flux deploy, or an operator's resources in its namespace, and most roles in a namespace with a ServiceAccount that does. First, [see what to look for](https://docs.kubelatch.com/concepts/native-sso/#upgrading-from-0-69), bots included.
- `helm upgrade` now stops when `extraEnv` or `secrets.env` has a variable that one of the chart's own values sets to something else, which could leave a protection off: leave it in one place. It also refuses, before applying anything, the values that kubelatch wouldn't start with.
- Two things stop by themselves as you upgrade. Whoever a domain let into a group that owns something [decides nothing there](https://docs.kubelatch.com/operate/groups/#who-decides) until an administrator says so, and nobody keeps a permission on a [protected namespace](https://docs.kubelatch.com/concepts/tiers/#protected-namespaces). Tell them before.

### Security

- **Medium severity.** Whoever ran a cluster could keep it from being deleted from kubelatch, by hand or as its expiry passed. It goes now whatever it answers.
- **Low severity.** Disabling a bot now also ends its agents' sessions, their open approvals and the permissions given to them by approval. Until now a bot enabled again within those minutes got the approved role back. To end one that is in force on a bot you enabled again, revoke it on its page.
- **Medium severity.** Whoever a domain rule added to a group that owns an environment, a cluster or another group decided there. Now they decide nothing until an administrator lets them, and those already in stop deciding when you update. Say who decides on the group's page; the bell says where.
- **Low severity.** Whoever got hold of an enrollment link could take the cluster to a server of theirs. A link is now [for one address](https://docs.kubelatch.com/operate/clusters/#script-options): the one written when it was generated or, if none was, the one the cluster has. Write it if somebody else is going to run the command.
- **High severity. Upgrade now.** Whoever ran a workload in a namespace could leave it open to everyone who gets into the cluster, and keep that access after their permission ended. Apply the bootstrap again on every managed cluster, and look under **Access around kubelatch** for what everyone has.
- **Low severity.** A password typed by mistake in the login's field stayed in the control plane's log, and went out with it. It is no longer kept. Look there for a `login.failure` whose login reads like one, and have that person change theirs.
- **Low severity.** A cluster where somebody had changed the `kubelatch-reconciler-jail` policy from inside still showed as ready. kubelatch now compares its policies with the ones it gave, and such a cluster goes to **Error**. If you changed one on purpose, apply the bootstrap again.
- **Medium severity.** A credential that only [registers clusters](https://docs.kubelatch.com/operate/clusters/#the-registration-credential) could keep permission changes from reaching another cluster: what you granted there didn't arrive, and what you took out of a role went on working. Revoking, expiry and disabling an account were never held up.
- **Medium severity.** When two administrators edited the same role, the second could give back a group, a cluster or a rule that the first had taken out, and the page didn't say so. It now [lists all that a save changes](https://docs.kubelatch.com/operate/roles/#edit-a-role). Look at the latest edits of your roles in **Audit**.
- **Low severity.** A tab left open kept what one person had read after somebody else signed in from another tab. Each time you go back to a tab, it asks who is signed in: for somebody else it starts again, with nothing of the first person.
- **Medium severity.** An agent that kept asking for what it was refused could take the server down. After 60 refusals in an hour it now has to [stop asking](https://docs.kubelatch.com/operate/agents/#troubleshooting), and **Worth a look** lists its last 20 and counts the rest.
- **Low severity.** At a restart, whoever could write in the database could put another audit in the place of the sealed one, and only the log said so. kubelatch now asks every administrator [whose key signed it](https://docs.kubelatch.com/operate/audit/#another-key). After updating, check yours against a seal kept outside.
- **Low severity.** An environment that asks for something before **Cluster permissions** or **Getting in** asked for nothing before changing an APIService, an admission policy or webhook, or an OpenShift group, nor before opening the console of a KubeVirt virtual machine. Now it does.
- **Medium severity.** The audit could say that a change was denied, or that its client had hung up, when the cluster had made it. Such a row now says [It may have been done](https://docs.kubelatch.com/operate/audit/#whats-in-each-row). Among the older ones, check the changes with `499`, and those cut with `403` or `503`. Upgrade at your next window.
- **Medium severity.** Through kubelatch, a `developer` of one namespace could take the traffic of another team's Service, and a volume could be deleted without what its environment asks for first. The new bootstrap refuses both: apply it again on every managed cluster.
- **Low severity.** At each start, the log warns when kubelatch is served over http with no TLS, where passwords and credentials travel in clear text. And a page that opens kubelatch in a window no longer has any hold of it.
- **High severity. Upgrade now.** Somebody on the same network, with no account, could make your terminal show their own sign-in code and get you to approve it: they stayed in as you for 12 hours. Update the `kubelatch` CLI on every computer.
- **High severity. Upgrade now.** Somebody with an account could keep it from being disabled, by hand or by GitHub, for as long as they wanted. **Disable** now ends at the first try. After upgrading, look in **Users** for an account that you disabled and that is still enabled.
- **Low severity.** A request that **Audit** showed as a dry run could give a ServiceAccount token that worked. It no longer passes for one. Look at the earlier dry runs on `serviceaccounts/token`: each that ended well gave a token. Upgrade at your next window.
- **High severity. Upgrade now.** Somebody with any permission could keep the server down for up to a day with agents of their own. Each person can now have 50 connected at once. If it happens to you before you upgrade, revoke that person's permissions.
- **High severity. Upgrade now.** Somebody who had held a token for a moment could still delete with it after it was revoked or had expired, in 0.67.0 to 0.69.0. If one of yours leaked, look in **Audit** for deletions made with it after you revoked it.
- **High severity. Upgrade now.** Anybody with one permission could leave the server without memory by issuing credentials without end, and years of permissions and CI tokens did it by themselves. The lists no longer take more memory as they grow.
- **Low severity.** A custom role could be called `viewer` or `cluster-admin`, and whoever approved a request read it as that one. It can't any more, whatever its capitals, accents or spaces. The ones that are called so keep the name: [**Roles**](https://docs.kubelatch.com/operate/roles/#the-roles-page) says which, to rename them.
- **Medium severity.** Whoever administers a single namespace could take the server down when somebody opened the cluster's page. Group and user names over 253 bytes are now counted there and not listed: no role can have them.
- **High severity. Upgrade now.** Whoever could name a cluster, a machine that registers them included, could take the tokens of the people who download a kubeconfig, and run commands on their computers. [See whether anybody did](https://docs.kubelatch.com/operate/upgrade/#the-names-of-your-clusters).
- **Low severity.** A small YAML made on purpose could take the server down when an administrator imported a role from it. A YAML with aliases is no longer imported.
- **Low severity.** When a variable was wrong and its value had a password, such as the database's address put in `KUBELATCH_BASE_URL`, the error in the log repeated it. If a kubelatch of yours has failed to start that way, change that password.
- **Low severity.** With GitHub or OIDC on, anybody could lock a break-glass account out, and passwords were easier to guess than they should be. Now only the address that gets it wrong waits, and the administrators [are told](https://docs.kubelatch.com/operate/notifications/#break-glass-tried). Check that its password is long.
- **Low severity.** A webhook, or the document that an AI agent's client identifies itself with, could be at an IPv6 address that isn't public, such as a site-local one. kubelatch no longer connects there. For a receiver inside your network, [allow private addresses](https://docs.kubelatch.com/operate/notifications/#private-addresses).
- **Medium severity.** Going back a version without restoring the database left the newer protections off, and nothing said so. kubelatch no longer starts [on the database of a later version](https://docs.kubelatch.com/operate/upgrade/#older-than-its-database). If you have gone back, look at what is off.
- **Medium severity.** A cluster enrolled by mistake with the context of another one gave people, in that other one, the permissions they had in it. kubelatch now says [which cluster it is](https://docs.kubelatch.com/operate/clusters/#a-cluster-that-is-registered-already) and stops. If **Needs attention** names two of yours, delete the one you don't need.
- **Medium severity.** One account could take the server down with a few hundred requests, open or abandoned. Now there's [a limit to how many can be open at once](https://docs.kubelatch.com/concepts/request/#how-many-requests-an-account-can-have-open), for each account and for all of them together. Upgrade, and give the server more memory if your controllers keep hundreds open.
- **Medium severity.** Some roles gave control of a whole cluster and kubelatch took them for ordinary ones: they could be granted for months, to a group, by an owner, or by an environment without approval. They now need an administrator and an expiry of 8 hours at most.
- **Medium severity.** Protecting a namespace with `KUBELATCH_PROTECTED_NAMESPACES` now also [stops the permissions people already had there](https://docs.kubelatch.com/concepts/tiers/#protected-namespaces), from the first reconciliation after you upgrade. Until now they went on, and some people lost the rest of the cluster instead.
- **Low severity.** Whoever runs a cluster could receive the kubelatch token of a person whose client also says it as it opens a WebSocket. kubectl and the usual clients don't. If you use one of your own that does, issue it another credential. Upgrade at your next window.
- **Medium severity.** While an access review was open, and for the seven days after, anybody with an account could take the server down.
- **Medium severity.** An open shell, port-forward or `watch` went on after somebody took it out of the role, or after its permission stopped taking effect in the namespace. It's now [cut within 10 seconds](https://docs.kubelatch.com/concepts/request/#revoking-cuts-whats-already-open). Upgrade: the restart closes the ones that are still open.
- **High severity. Upgrade now.** Somebody with one small permission could leave everybody without access to their clusters for as long as they liked, and a slow identity provider could do the same with nobody's help. Each replica now opens up to 7 connections more: check that [your Postgres allows them](https://docs.kubelatch.com/operate/upgrade/#postgres-settings).
- **High severity. Upgrade now.** Somebody with the smallest permission could make the server die a few seconds after every start, and it didn't recover by itself. If it happens to you before you upgrade, [give it more memory](https://docs.kubelatch.com/operate/troubleshooting/#installation-and-startup).
- **Medium severity.** Anybody who reached kubelatch's port could write whatever they liked in its [log](https://docs.kubelatch.com/operate/troubleshooting/#the-server-log), lines that looked like its own among it. Upgrade, and don't take the lines of earlier versions as proof of anything.
- **Medium severity.** Anybody who reached kubelatch's port could fill the database's disk, and once it's full nobody gets in. Upgrade, and see [how much room yours has left](https://docs.kubelatch.com/operate/audit/#size). The audit log now keeps less of the requests with no valid token and of the sign-ins that fail.
- **Low severity.** The name of a token, or why it was revoked, could be written to read as something else to an administrator. Names, notes and reasons no longer take invisible characters, and the audit shows the ones that a request brings by their code.
- **Low severity.** The database held each webhook's address unencrypted, and whoever has a Slack or Teams one can write in the channel. The server now encrypts the ones there are when it starts, and an earlier version can't read them. Backups from before still have them: if one got out, change them.
- **Medium severity.** An agent could get a Secret's values without asking for them, from the copy that some tools leave in an annotation, and whoever opened the approval of its change saw them. That copy is hidden now, and past approvals on Secrets lose their change. If your agents read such Secrets, change their values.
- **Low severity.** A CI rule of GitHub showed the repository's name, which nobody verifies, and only a tooltip had the ids that it checks. The list, the bot's page and the form show them now. Compare them in the rules whose name somebody typed.
- **Low severity.** An agent's site could be written with letters that look like a known one's, and the page where you authorize it said that it was published there. Only sites written in ASCII are accepted now.
- **Medium severity.** If somebody else changes [an environment's rules](https://docs.kubelatch.com/operate/environments/#the-environments-page) or [a bot's registration rule](https://docs.kubelatch.com/operate/clusters/#the-registration-rule) while you edit them, saving no longer puts the old ones back: nothing is written, and the panel shows what there is now. If several of you administer, look over your environments' rules.
- **Low severity.** Where a cluster adds something privileged to `viewer`, such as reading Secrets, an owner or the rule of an environment could give it. It now takes an administrator, and lasts 8 hours at most, like any [privileged permission](https://docs.kubelatch.com/concepts/native-sso/#the-8-hour-rule).
- **Low severity.** A link to the form of a request could bring a reason, and say that it came from a `403` or from an agent, as if the person or the cluster had said it. The form and whoever decides now read what came with the link, and kubelatch checks where it says that it comes from.
- **Medium severity.** Somebody who administers when they ask could give themselves a permission with no expiry and keep it once their time was over, and the others didn't hear of it. Now they get an e-mail and a notice with [what is still there](https://docs.kubelatch.com/operate/users-bots/#after-a-while).
- **Medium severity.** What an administrator had half done outlived their role: a command to enroll a cluster still worked, and a change of theirs could still be approved, once they had it back. Both now end when they are disabled or [stop administering](https://docs.kubelatch.com/operate/users-bots/#disable-and-enable).
- **Medium severity.** What an administrator had made, such as tokens of bots, CI rules and webhooks, went on working once they were gone, and nobody was told. Now kubelatch says so before you disable them, and [their page](https://docs.kubelatch.com/operate/users-bots/#what-stays) lists it to take it away.
- **Medium severity.** Part of what an agent wrote could be missed by whoever approved it: a line that read as a comment and ran as a command, or one that the page took for the server's and left out. The page of an approval now shows all that will be written. Upgrade if anybody approves what your agents write.
- **Medium severity.** Moving a cluster could leave `admin` to whoever asked for it, or permissions with no maximum, without a word: an environment that grants a role without approval read **No rules**. It now [says so first](https://docs.kubelatch.com/operate/environments/#place-clusters-in-an-environment), also when you delete one. Check what yours grant.
- **High severity. Upgrade now.** With the rule of two people, whoever had created another administrator's account could keep a way into it and approve their own changes from it. [Confirm who uses each account](https://docs.kubelatch.com/operate/four-eyes/#whose) of your administrators once, after upgrading: it now closes everything in it.
- **Medium severity.** An owner could give access to a group and then come into it through its GitHub team or its group of the provider; with the rule of two people, so could an administrator. Now they wait outside until an administrator lets them in. See who waits on the group's page and in the bell.

### New

- When a cluster loses part of its bootstrap, because somebody deleted or changed a policy of kubelatch or applied an old manifest, every administrator gets an e-mail, and the cluster's page says [what is missing and how to put it back](https://docs.kubelatch.com/operate/notifications/#a-cluster-that-loses-part-of-its-bootstrap).
- When an administrator makes a token in your name, you get [an e-mail and a notice](https://docs.kubelatch.com/operate/notifications/#token-made) with who made it, for which cluster and until when.
- A cluster's page now shows, under **Access around kubelatch**, what a ClusterRole adds to a role of kubelatch's with a label, when it gives something privileged. It is new until somebody accepts it, with the same notices.
- **Close the other sessions**, in **My account**, now signs you out of your other browsers too, and not only of the CLI: [Your computers](https://docs.kubelatch.com/use/devices/#close-others). It's there for everybody, with a password or without one.
- When somebody keeps kubelatch so busy that the web doesn't answer, [`kubelatch-server user disable`](https://docs.kubelatch.com/reference/server-cli/#kubelatch-server-user-disable) disables their account from the server, by their login or by the id in the log.
- **Installation health** says how much [the audit log](https://docs.kubelatch.com/operate/audit/#size) takes in the database and how much it has grown in a week. The manual has the alert to set, what a year takes and [what to do if the disk fills up](https://docs.kubelatch.com/operate/audit/#full-disk).
- On a cluster that names people by their e-mail or their GitHub login, its page says when somebody gets in by [the name another account had](https://docs.kubelatch.com/operate/clusters/#names-taken) and the cluster itself gives that name something.
- Audit finds a request by its `Audit-ID`: paste the id, or the line that `kubectl -v=8` prints, in the new box of the bar. Each request also has [an address of its own](https://docs.kubelatch.com/operate/audit/#search-cluster-requests), to link to from a ticket or an alert.
- kubelatch tells its administrators by e-mail, and by webhook with the event `edition.ending`, that Pro is about to end and that it has, and what stops: the audit is no longer sealed or sent anywhere. Tick the event in the webhooks you already have. [The end of Pro](https://docs.kubelatch.com/operate/notifications/#end-of-pro).
- The chart can run the exact image that you've checked with cosign, and not whatever its tag points at by then: set `image.digest` in the values. How to get it is in [Verify a release](https://docs.kubelatch.com/operate/verify-release/#check-the-image-and-the-chart).
- At startup, the log warns of each variable that kubelatch doesn't know, with the one you may have meant: a protection with its name wrong wasn't there, and nothing said so. **Installation health** says in one row which [protections](https://docs.kubelatch.com/operate/editions/#the-edition-page) are on.
- [Access reviews](https://docs.kubelatch.com/operate/access-reviews/#what-is-in-it) now ask the administrators which owners go on being so: the ones nobody confirms stop being owners at the close, so the next one will ask about more than the last. A person's page says what they own.

### Changes

- The form that grants a role with exec says when the namespace doesn't enforce Pod Security, since a shell in a privileged pod is one on the node. An environment's rule no longer gives such a role there without approval: somebody decides.
- When GitHub's list lacks many of the linked people at once, kubelatch no longer disables them: it tells the administrators, who see who they are in **Users** and say whether they are gone. Nobody is disabled either while the GitHub App cannot read the members.
- With the rule of two people, accepting any access around kubelatch waits for another administrator, and not only one that gives everything.
- Extending a permission on an environment or a label, and [**Check again**](https://docs.kubelatch.com/operate/environments/#check-again), now list each cluster that the permission comes to reach or stops reaching, before you confirm and after. Extending could add a cluster, and **Check again** take one away, without saying so.
- An application opened through the cluster, by `…/proxy/`, can send 100 headers in an answer, and the limit was 500. Whoever asks for one with more gets a `502` [that says so](https://docs.kubelatch.com/reference/errors/).
- A person can have 100 credentials in force, and a bot 1,000. With 100 CLI sessions open, one more closes the one that has gone unused for longest. Credentials that are over are deleted with the audit, and never before 30 days.
- **Installation health** now warns when everybody who always administers signs in with your OIDC provider: if it refused them, nobody would be left. Keep a [break-glass account](https://docs.kubelatch.com/operate/accounts/#break-glass-accounts). The log and the bell say so too if it comes to happen.
- With the bootstrap of this version, nobody gives anything through kubelatch to whoever has not signed in to the cluster (`system:unauthenticated`, `system:anonymous`), `cluster-admin` included, as with `system:authenticated` until now. Do it with the cluster's own access.
- With the chart, an upgrade takes the old pod away only once the new one has worked for 30 seconds, so a version that doesn't stay up never replaces one that does. Each upgrade takes that much longer.
- When the server runs short of memory, [whoever is filling it](https://docs.kubelatch.com/concepts/request/#how-many-requests-an-account-can-have-open) pays: kubelatch cuts the requests whose data waits for a client that doesn't read it. The audit and the log say whose they were. If they're yours, give the server more memory.
- Nobody gets more than ten e-mails an hour about [CLI sign-ins to their account](https://docs.kubelatch.com/operate/notifications/#a-new-computer), or thirty a day. Past that, one at the end of each hour says how many more there were.
- The bell now also tells whoever administers only when they ask [what is wrong](https://docs.kubelatch.com/operate/notifications/#what-is-wrong): a cluster in error, a provider that fails, a license that ends. And an e-mail goes out a week and a day before a cluster's tokens expire, or people lose their access.
- When you move a cluster to another environment, kubelatch [says first](https://docs.kubelatch.com/operate/environments/#place-clusters-in-an-environment) who comes to own it and who no longer does, and asks even if nothing else changes. When you delete an environment, it names the owners that go with it. The control log names them too.
- Before you delete an environment, kubelatch says which bots register clusters in it: the ones they register from then on have no environment, so none of its rules. If you have deleted one, check the [rules of your bots](https://docs.kubelatch.com/operate/clusters/#clusters-registered-by-a-machine).
- Before something critical, such as naming an administrator, granting `cluster-admin` or giving themselves access, whoever administers [confirms it's them](https://docs.kubelatch.com/operate/users-bots/#critical-confirm), and again after 5 minutes. A script that uses their session has to do it too.
- A change that the cluster already has goes on if you press Ctrl-C or your network drops, for a minute at most, and [its row in the audit](https://docs.kubelatch.com/concepts/request/#7-the-response-comes-back) says what the cluster did. Before, it only said that the client had hung up.

### Fixes

- On a cluster whose page shows a problem, such as a permission in a namespace that no longer exists, a permission could take a minute to work if somebody gave it while kubelatch was applying another one. Now it takes a few seconds, as on any other cluster.
- An invitation or enrollment link, or an agent's token, pasted by mistake in a search or a filter no longer stays in the page's address nor goes to the server. In the filters of Audit, no credential does.
- If kubelatch can't finish [deleting a cluster](https://docs.kubelatch.com/operate/clusters/#delete-a-cluster) after cleaning it up, it now says so and puts its permissions back at once. Until now the cluster could stay ten minutes with nobody able to enter it.
- With two or more replicas, a license key pasted in **Edition** now reaches the others within a minute. It used to take up to an hour, and one that didn't have it yet could delete audit and webhook deliveries that Pro keeps.
- Changing your own password now cancels a pending link into your account, which could still set another one. The manual says [what each thing closes](https://docs.kubelatch.com/operate/users-bots/#what-closes) and what to do if you think somebody else is in an account.
- An administrator can approve what a bot's agent asks for when the bot already has that role; it used to fail and stay pending. The bot's writes there then run without approval for the minutes it asked for, its permission stays as it was, and the page says that this is what is approved.
- An agent's approved write that kubelatch itself refuses as it runs, or can't send, keeps its approval, and both the page and the agent say that it didn't reach the cluster. It used to read as run once, with the cluster's answer, and had to be approved again.
- Saving a role that would leave people without it, because it now gives something privileged where they have it for more than 8 hours, is [refused with where they are](https://docs.kubelatch.com/operate/roles/#edit-a-role). It used to be saved, and those people lost the whole cluster.
- When a permission of yours is extended, the agents you gave it to go on with it until their session ends; they used to lose it at its old end. An access that you approve for an agent goes on in the same way, up to the minutes that it asked for.
- Creating a person through the API checks that their e-mail is a single address, as changing it did: with anything else they got no notice, and their first sign-in with the provider did not find the account.
- An owner was offered to extend permissions and memberships whose later date the server refused once it was sent. Now their own, a bot's and those of a group they are in offer [**Shorten**](https://docs.kubelatch.com/operate/permissions/#owners), and what only an administrator changes says so.
- Some changes made at the same moment, such as saving an environment while kubelatch checked one of its clusters, ended in an internal error and had to be made again. Now one waits for the other.
- `kubelatch kubeconfig --merge` no longer deletes a cluster of yours whose name begins with `kubelatch-`, and `-o` no longer replaces a file with entries that kubelatch didn't write unless you add `--force`.
- When the database moves to another node, kubelatch is back within seconds and nobody has to restart it. While the database doesn't answer, requests get a `503` instead of waiting without end.
- In 0.69.0, an upload to something behind a Service or a pod broke off half way when it began to answer before it had read everything, as a build that shows its progress does. It arrives whole again.
- An error that kubelatch didn't foresee, with one cluster, one person or one request, no longer stops the whole server. The bell and **Installation health** say [which background task fails](https://docs.kubelatch.com/operate/troubleshooting/#background-tasks) and since when.
- Giving back everything that an [access review](https://docs.kubelatch.com/operate/access-reviews/#give-back-what-was-taken-away) took away now takes a minute or two with thousands of permissions, instead of hours. What another administrator has to approve is asked for together, at the end.
- An e-mail about security is no longer lost because Resend says "not now": those go out first and are tried for three days. When [one doesn't go out](https://docs.kubelatch.com/operate/notifications/#mail-not-sent), the bell and **Installation health** tell every administrator.
- A new [access around kubelatch](https://docs.kubelatch.com/operate/clusters/#access-around-kubelatch) is told of even while the replicas run different versions or protect different namespaces, as in an update. It used to be listed as one that was already there, and nobody heard of it.
- With the rule of two people on, what an administrator saves no longer takes seconds: kubelatch [turns `jit` off](https://docs.kubelatch.com/operate/upgrade/#postgres-settings) on its connections to Postgres, which brings it on.
- When something that a change depends on couldn't be read, the change went ahead: **Replace with an 8 h permission** revoked one and couldn't give the other. It waits now, and so do a cluster's identity template and moving members to another group. They say so, with **Try again**.
- A new permission no longer costs a person the rest of their access to the cluster until it gets there, and neither does a group the cluster leaves out. The `403` says whether to try again in a few seconds or to [ask an administrator](https://docs.kubelatch.com/operate/troubleshooting/#permissions-and-proxy).
- With [`KUBELATCH_AUDIT_RETENTION`](https://docs.kubelatch.com/reference/configuration/#kubelatch_audit_retention) at `0` the audit is still kept for good, but what isn't audit no longer piles up: the CI tokens already used, the CLI sign-ins that expired and the webhooks' deliveries, which are kept for 90 days.
- What a server had open when it stopped without warning no longer stays **In progress** in the audit for good: once the access that it was opened with is over, its row says that [its end was never written down](https://docs.kubelatch.com/operate/audit/#whats-in-each-row).
- When somebody approves something sensitive for their own agent and leaves a note, the card of the [webhook](https://docs.kubelatch.com/operate/notifications/#slack-and-teams) now gets to Slack. It had one field too many, and Slack refused it.
- A cluster that answers slowly no longer delays the others: each replica now [reconciles up to three clusters at once](https://docs.kubelatch.com/operate/clusters/#reconciliation), and the slow ones wait for each other, apart. A single one could keep a change elsewhere waiting for minutes.
- An upgrade has ten minutes for its migrations, and not two: with a large audit log, the pod restarted halfway and began again every time. If yours needs longer, raise `startupProbe.failureThreshold` ([how long they take](https://docs.kubelatch.com/operate/upgrade/#how-long-they-take)).
- The figure of a cluster's credentials counted only the ones restricted to it, and led to a longer list. It counts every one that opens the cluster, as the list does.
- When the e-mail provider doesn't answer, the webhooks go out on time. They used to wait behind the e-mails: half an hour, with sixty of them to send.
- Authorizing an agent through the API without `writes_need_approval` now makes its writes wait for approval: send `false` if it may write without asking. Refusing an agent is now in the control log, as `agent.authorization.deny`.
- An agent's session page no longer says that it has made no tool calls when its last fifty requests were only of API discovery: the timeline shows what the agent did, and discovery only when you check its box.
- The bell, **Home** and **Installation health** say when kubelatch [couldn't read something](https://docs.kubelatch.com/operate/notifications/#in-the-bell), with **Try again**. Before, they left it out, and could say **Nothing pending**.
- Three confirmations say what they left out: deleting a group, what it owns and is left with no owner; enabling an account, what comes back with it, first of all that it administers; and deleting a cluster, how many lose access. A group that a sign-up rule fills says which rule to remove first.
- [Deleting a cluster](https://docs.kubelatch.com/operate/clusters/#delete-a-cluster) now closes the access requests that waited for something on it, with their event and the `access_request.decided` webhook, and its line in the audit says how many permissions, owners, credentials and requests went with it. **Reconcile** leaves a line too.
- Pages say what they left out: **Users**, that the identity provider's state couldn't be read, so there may be requests to join; deleting a role, the environments that give it without approval; Audit, that an edit lets a role be given on the whole cluster.

## 0.69.0 (2026-12-29)

### Before you upgrade

- This release changes the database. Going back to the version before means restoring the backup taken before upgrading ([Upgrade kubelatch](https://docs.kubelatch.com/operate/upgrade/#upgrade-kubelatch)).
- kubelatch only speaks HTTP/1.1 now, also when it terminates TLS itself. If a proxy or a load balancer of yours speaks HTTP/2 to it, change that before upgrading ([Ingress](https://docs.kubelatch.com/operate/install/#ingress-alternative)). `kubectl`, browsers and the CLI adapt on their own.

### Security

- **Low severity.** With somebody's web sessions already closed, a CLI sign-in they had approved in the 10 minutes before still gave a token. Upgrade at your next window.
- **Medium severity.** Whoever administers one cluster, writes in one that an agent reads, or has an agent of their own, could leave everybody without access to all of them. Upgrade.
- **Medium severity.** An administrator whose account had been disabled, or whose role had been taken away, could still finish an action that they had begun before. Upgrade at your next window.
- **High severity. Upgrade now.** Anyone who could reach kubelatch, without an account, could take it down with a few dozen connections that they left half way. It gave access to nothing, but nobody works through it while it is down.
- **Low severity.** If a webhook's receiver answered with an error that repeated the address, **Deliveries** showed it whole to administrators, and in Slack and Teams the address is the credential. It no longer does, in older deliveries either. If any had failed, replace the address in the service that gave it.

### New

- **Access reviews (Pro).** Start one in **Access reviews**, once or every few months: the owners, or the administrators, say whether each permission is still needed. What nobody confirms by the date is taken away, and can be given back for 7 days. It ends in a signed report for the auditors.
- **Permissions says who uses what (Pro).** Each one shows when it was last used, and two filters list the ones nobody has used in 90 days and the ones a smaller role would cover. Take them away or lower them, one or many.
- **An administrator can have an end (Pro).** Name somebody administrator until a date, or let them ask for it when they need it: for 15 minutes to 8 hours, with a reason, and the others are told. Whoever has a date gets an e-mail a day before. **Always** stays as it was.
- The audit goes to your own system by itself (Pro): every request and every change reach your webhook or your S3 bucket in under a minute, signed. Set [`KUBELATCH_AUDIT_WEBHOOK_URL`](https://docs.kubelatch.com/reference/configuration/#kubelatch_audit_webhook_url) or [`KUBELATCH_AUDIT_S3_BUCKET`](https://docs.kubelatch.com/reference/configuration/#kubelatch_audit_s3_bucket). There is also a CSV and a read-only token.
- GitLab, Bitbucket, Azure DevOps, CircleCI, Buildkite and any platform that signs OpenID Connect tokens can now get a one-hour credential for their bot, as GitHub Actions does, with no token stored there. Add the issuer on the CI page.
- kubelatch tells the administrators when a cluster no longer lets it look, for example because somebody took its permissions away, and when it can again: in the bell, by e-mail and, in Pro, in your webhooks once you tick the two new events.
- An environment can ask people to confirm that it is them before something sensitive on its clusters, such as deleting, changing permissions, reading a Secret or going into a container (Pro). The error brings the link where they do it, with a passkey, their password or their identity provider.
- From this version of the CLI on, a session is good only on the computer where it was opened: update kubelatch there and sign in again. My account lists your computers, a new one sends you an e-mail and, with Pro, an environment can take only the approved ones.
- An environment can say which networks its clusters are reached from, for people and their agents, for bots or for CI (Pro). Before you save it you see who it would have stopped in the last seven days, and each request that it stops is in the audit.
- A cluster's page shows who has privileged access around kubelatch: people, groups and ServiceAccounts, with the binding that gives it. The bell tells of each new one. With Pro, e-mail and webhook do too, and each one can be accepted with a reason.
- **Critical changes can need two people (Pro).** With `KUBELATCH_ADMIN_FOUR_EYES=true`, naming an administrator, granting something privileged or giving yourself access waits until another administrator approves it.
- The audit is sealed every minute (Pro): changing or deleting what is sealed leaves a trace that [`kubelatch-server audit verify`](https://docs.kubelatch.com/operate/audit/) finds, and an auditor can check it without kubelatch. The server's log keeps the last seal every hour: send it to another system.
- An environment can ask for another person's approval before something sensitive on its clusters, such as deleting a namespace or changing permissions (Pro). Whoever runs the command asks for it with a reason and, once approved, it opens for a while to that session alone.
- **Worth a look (Pro).** kubelatch tells administrators when a credential does what a copy of it would: a session in two places at once, a bot from a new network, many refusals, many Secrets, or somebody's first time inside production. It stops nothing. It's in **Audit**.

### Changes

- **Audit** says what changed when somebody saves a role, a registration rule, a domain's rule or what an environment gives without approval, and not only that it was saved.
- Linking GitHub or your identity provider in **My account** asks you to confirm that it's you first, so that a copied session can't open another way in. If you have nothing to confirm with, link it within five minutes of signing in.
- The chart's probes ask a port of their own, 8081, so a flood of connections doesn't make Kubernetes restart kubelatch. If you deploy it without the chart, set [`KUBELATCH_HEALTH_LISTEN`](https://docs.kubelatch.com/reference/configuration/#kubelatch_health_listen) and point your probes there.
- The web interface loads faster, above all from far away: its files travel compressed, less than half of what they took, and the browser keeps them until the next version.

### Fixes

- `kubelatch login` waits for the approval in the browser for 10 minutes, as the page says. It gave up after 5, and approving later led nowhere.
- Whoever a cluster lets act as its ServiceAccounts through constrained impersonation, on by default since Kubernetes 1.36, now counts as privileged: their permissions need an expiry of 8 hours at most. Revoke the ones that last longer and grant them again.
- Pasting an expired license key over one still in force ended Pro at once. kubelatch now refuses it and keeps the key it has.
- **Your connection**, on Home, no longer says that the CLI is not signed in once you have signed in with it.
- On **Home**, "Ask for an extension" and "Issue a matching one" stay inside their day of **Your week** instead of running over the next one.
- On OpenShift, reading the Secrets of an ImageStream (`imagestreams/secrets`) now counts as reading Secrets, so a permission that allows it needs an expiry of 8 hours at most. Revoke the longer ones and grant them again: until then, whoever has one may lose access to that cluster.
- A binding with a NUL character in one of its names no longer keeps kubelatch from recording how its cluster is: the cluster's page shows it, with that character replaced.
- The first time you open a page of the web, the focus goes to its title and a screen reader says it. Until now it said the title of the page you came from.
- A confirmation taller than the window now scrolls. With a long list, such as when moving a cluster or removing somebody's permissions, its buttons could be left off the screen.

## 0.68.0 (2026-12-28)

### Before you upgrade

- This release changes the database. Going back to the version before means restoring the backup taken before upgrading ([Upgrade kubelatch](https://docs.kubelatch.com/operate/upgrade/#upgrade-kubelatch)).
- The tokens kubelatch uses on each cluster last 30 days and renew by themselves once you apply the bootstrap again; until then nothing changes. kubelatch then deletes the Secrets they came in, so a script that reads them has to apply the manifest first ([Tokens that expire](https://docs.kubelatch.com/operate/clusters/#tokens-that-expire)).

### Security

- **Low severity.** Somebody with an AI agent that asked to change many very large objects could make kubelatch run out of memory and restart when its requests were listed. The list no longer reads those objects; each request still shows its own.
- **Low severity.** kubelatch is built with Go 1.26.12, which fixes four faults in Go's HTTP code (CVE-2026-97044, CVE-2026-97047, CVE-2026-97048 and CVE-2026-97053). None of them lets anyone into a cluster; upgrade at your next window.
- **High severity. Upgrade now.** Anyone who could reach kubelatch, without an account, could make it run out of memory and restart whenever somebody opened Audit. It gave access to nothing, but nobody works through it while it is down. The audit now cuts the longest texts of a request and says how much is missing.
- **High severity. Upgrade now.** Anyone who could reach kubelatch, without an account, could take it down for a while: ten requests made it run out of memory and restart. It gave access to nothing, but nobody works through it while it is down.
- **Medium severity.** Re-enrolling a cluster with new tokens now ends every earlier one. Until now many clusters gave back the same token, so a stolen one went on working. If you rotated a cluster's tokens after a leak, do it again ([Rotate the ServiceAccount tokens](https://docs.kubelatch.com/operate/clusters/#rotate-the-serviceaccount-tokens)).

### New

- A right password of a break-glass account that goes no further than the second factor now tells the administrators and the account itself, by e-mail and in the bell: somebody knows that password. Webhooks have an event for it: tick it in the ones you already have.
- You can change the encryption key without enrolling clusters again: `KUBELATCH_ENCRYPTION_KEY_SECONDARY` opens what the old one sealed and `kubelatch-server reseal` seals it with the new one. The manual has the steps, and others for a key that leaked.
- With `KUBELATCH_MAX_GRANT_TTL` you set the longest a new permission may last on the whole instance, however it is granted, and with `KUBELATCH_MAX_GRANT_TTL_BOT` a longer limit for bots. Permissions that already exist do not change ([A cap for the whole instance](https://docs.kubelatch.com/operate/permissions/#a-cap-for-the-whole-instance)).
- Pro: a group can take its members from a group of your identity provider or from a GitHub team. People enter and leave with it, and a membership nobody confirms for 7 days ends. Set `OIDC_GROUPS_CLAIM` to use your provider's groups.
- Disable someone in your OpenID Connect provider and their kubelatch access ends within about 15 minutes, live connections included. Sign in through the provider once for it to start. `OIDC_RECHECK_INTERVAL` changes the pace or turns it off.
- An instance can demand its OpenID provider's second factor: with `OIDC_REQUIRED_AMR` or `OIDC_REQUIRED_ACR` set, nobody signs in through the provider, links their account or enrolls a cluster without it. First look in the audit log at what your provider already sends.
- Accounts that sign in with a password can have a [second factor](https://docs.kubelatch.com/operate/second-factor/): a passkey or an authenticator app, with recovery codes. Set up your break-glass accounts today. With `KUBELATCH_REQUIRE_SECOND_FACTOR=true`, nobody signs in with a password alone.
- A web session can last less than 12 hours ([`KUBELATCH_SESSION_TTL`](https://docs.kubelatch.com/reference/configuration/#kubelatch_session_ttl)) and close by itself when nobody uses it ([`KUBELATCH_SESSION_IDLE`](https://docs.kubelatch.com/reference/configuration/#kubelatch_session_idle)), with a warning a minute before. Nothing changes until you set them.

### Changes

- Changing your password no longer extends the web session you're in: it still ends 12 hours after you signed in. Giving the wrong current password five times in a row now locks the account for 15 minutes, as it does when you sign in.
- An open `exec`, `logs -f` or `port-forward` is now closed when kubelatch has been unable to check the person's access for 5 minutes, as in a long database outage: nobody revoked meanwhile stays inside. A shorter failure closes nothing.

### Fixes

- A request that ends while the database is down now gets its status and its reason in the audit once the database is back. It used to stay without either for good.
- On a cluster whose environment allows less than 8 hours, "Replace with an 8 h permission" revoked the permission and then could not grant the new one. The new permission now lasts what the environment allows, and the button says how long.
- On a phone, when the tabs of a list take two rows, the second one no longer falls over the search field below.

## 0.67.0 (2026-11-27)

### Before you upgrade

- After upgrading, a cluster refuses requests through kubelatch until the new version has reconciled it once, usually seconds after it starts. If one still refuses them once the upgrade is over, click **Reconcile** on its page ([Permissions and proxy](https://docs.kubelatch.com/operate/troubleshooting/#permissions-and-proxy)).
- In each virtual cluster, such as a vCluster, apply the bootstrap again after upgrading: until then, inside it a person with admin on a namespace can bind their own name, and an AI agent can bind people and groups ([Virtual clusters](https://docs.kubelatch.com/operate/virtual-clusters/#who-a-request-comes-from)).

### New

- With `KUBELATCH_ADMIN_SELF_APPROVE` on, an administrator approves their own access requests: right after asking, the page offers Approve and Deny, so an agent's request no longer waits for the break-glass account. Owners never can. See [Access requests](https://docs.kubelatch.com/operate/access-requests/).
- A custom role can now start from a Kubernetes `ClusterRole` YAML pasted or picked on the Roles page or from ⌘K: kubelatch checks it, points at each rule it refuses and opens the builder with its rules. See [Roles](https://docs.kubelatch.com/operate/roles/).

### Changes

- A bot whose writes need approval can no longer write with kubectl through kubelatch using its own tokens: it reads, and writes through the MCP tools, which ask for the approval. Its CI tokens write as before.

### Fixes

- Audit now tells a dry run as the cluster does, from a `DELETE`'s body too: a real deletion with a body and `dryRun=All` in the query no longer shows as a dry run, nor a dry run with its options in the body as a deletion. Earlier rows keep their old reading.
- From 0.38.0 to 0.66.0, an agent's deletion held for a person's approval deleted the object at once, before anyone decided, even when it was then denied. Deletions held for approval now wait for it.

## 0.66.0 (2026-11-20)

### New

- The Clusters diagram draws each cluster registered under a parent inside its parent's card, marked Virtual, and its boxes widen into the room the screen leaves so identifiers and labels read in full.

### Fixes

- The Clusters diagram ends at the bottom of the window: the page scrolls only when the drawing is taller than the room left.

## 0.65.0 (2026-11-17)

### Before you upgrade

- This release changes the database. Going back to the version before means restoring the backup taken before upgrading ([Upgrade kubelatch](https://docs.kubelatch.com/operate/upgrade/#upgrade-kubelatch)).

### New

- In Pro, a bot can register and remove clusters by itself, such as the virtual clusters an operator creates, within the rule an administrator gives it: which ids, which API addresses, which environment and labels, and how many ([Clusters registered by a machine](https://docs.kubelatch.com/operate/clusters/#clusters-registered-by-a-machine)).
- In Pro, a cluster a bot registers can sit under a parent cluster and expire after the time its rule allows, unless the bot renews it; a webhook tells when a cluster is registered, removed or stops answering for 15 minutes ([Clusters registered by a machine](https://docs.kubelatch.com/operate/clusters/#clusters-registered-by-a-machine)).

## 0.64.4 (2026-11-17)

### Fixes

- Minor fixes.

## 0.64.3 (2026-11-16)

### Fixes

- Minor fixes.

## 0.64.2 (2026-11-16)

### Fixes

- Minor fixes.

## 0.64.1 (2026-11-16)

### Fixes

- The Claude Code plugin's hook now sends an agent that runs `kubectl top`, `kubectl describe` or `kubectl rollout status` to `top_pods` or `top_nodes`, `describe` and `rollout_status`. Before, `kubectl top` told it to ask you.

## 0.64.0 (2026-11-15)

### Before you upgrade

- Apply the bootstrap again on every managed cluster: its new admission policy keeps kubelatch's own names out of the bindings people write. Until you do, each cluster's page names any such binding ([Update the bootstrap](https://docs.kubelatch.com/operate/clusters/#update-the-bootstrap)).

### Security

- **Medium severity.** An agent's change to an existing object, approved by a person, could run on that object after it had changed, and the agent could turn that check off. An approved change to an existing object now runs only on the object the person saw, or fails.
- **Medium severity.** A shell, port-forward or log stream left open for longer than the audit retention period lost its audit row. Requests still in progress now keep their row until they end.
- **Medium severity.** Audit, My activity and Home's denied figure left out the requests kubelatch itself refused (an unknown or revoked token, a disabled account, no permission on the cluster) unless discovery requests were shown. They now appear by default and count as denied.
- **Medium severity.** A person's CLI session token alone could obtain a role that an environment grants without approval. Such requests now wait for a person to decide; filed from the web, the environment still grants them at once.
- **Low severity.** Someone holding a cluster's enrollment link, or a cluster's API server, could make kubelatch call other addresses on its network and read back part of the answer. That is no longer possible.
- **Medium severity.** The owner of a group holding a native role, or another permission only an administrator grants, could hand it to anyone by adding them to the group. Adding members to such a group, or lengthening their membership, is now an administrator's.
- **Medium severity.** A cluster that broke off an answer while an agent was reading it through kubelatch's MCP server stopped kubelatch for every cluster until it restarted. The call now fails alone.
- **High severity. Upgrade now.** A person granted admin on a namespace could keep it after the permission expired or was revoked. Apply the bootstrap again on every managed cluster, and delete any binding a cluster's page names.
- **Medium severity.** Anyone could register OAuth clients until the cap was full, and then no new agent could sign in for 30 days. A client that never completes a sign-in now expires after 6 hours, the oldest unused one makes room at the cap, and a warning event fires as the cap nears.
- **High severity. Upgrade now.** A registered cluster's API server could make kubectl and other clients send a person's kubelatch credential to another host, or repeat a request on another cluster in their name. If people use clusters that other teams run, consider revoking their long-lived credentials.
- **Medium severity.** Requests granted without approval could extend the same permission again and again, with no end, where the environment sets no maximum. A permission extended by requests now never ends more than 30 days from now.
- **High severity. Upgrade now.** A restore test run as the manual described could reach the managed clusters and put back the permissions of the backup, including access revoked since. If you test restores, run the test instance where it cannot reach your clusters, [as the manual now says](https://docs.kubelatch.com/operate/upgrade/#test-a-restore).
- **Medium severity.** "Remove all permissions" could report success while the account kept its permissions on an environment or a label, when the page had failed to read them. The action now waits for that read, and its dialog says what stays.
- **Medium severity.** Each sign-in request refused by the per-address limit wrote its own row to the control-plane audit log, so one client could keep filling it. A refused burst now leaves one row per address and minute, and the next row says how many were refused.
- **Medium severity.** Under heavy load or with a slow database, an open shell, port-forward or watch could keep working for longer than the promised 10 seconds after its access was revoked. kubelatch now keeps that bound, and logs a warning when the database is too slow to.

### New

- Drag the boxes and the clusters of the Clusters diagram to arrange them, or use Move earlier and Move later in their menus; your order stays in your browser and Reset order brings the default back.
- Clusters shows each cluster's labels as coloured chips in the List and in the diagram's cards, the same colour for the same label everywhere.
- `KUBELATCH_DB_MAX_CONNS`, or the chart's `postgres.maxConns`, sets the size of the server's connection pool to Postgres, also with the chart's CloudNativePG database.

### Changes

- The Clusters page uses the whole width, and its diagram lays the boxes out in rows, each hanging from kubelatch, so no environment seems to hang from another.
- Each replica now keeps up to 4 more connections to Postgres for the reconciler alone, so slow clusters no longer take the ones sign-in, the API and the proxy need. Make sure your Postgres allows them.

### Fixes

- When the server answers without the data it should, the CLI now fails with exit status 1 and leaves your kubeconfig as it was, and the web says the server failed, instead of showing that you have no permissions.
- A permission or membership can no longer be set to expire more than 10 years from now: a date past the year 9999 left the Permissions list, the groups and the CLI empty. To keep one with no end, leave it without an expiry.
- After the encryption key changes, a webhook whose signing secret can no longer be read is now marked in the Webhooks card of Edition, with what to do: delete it and add it again.

## 0.63.0 (2026-11-13)

### New

- A custom role granted to a whole cluster can now write cluster-scoped objects of API groups outside Kubernetes, such as the custom resources of your own operators, wherever the cluster serves them without a namespace ([Roles](https://docs.kubelatch.com/concepts/roles/#write-cluster-objects)).

## 0.62.0 (2026-11-12)

### New

- An agent that asks you for a role now waits for the answer and goes on by itself. When the role is beyond what you hold, it gives you the request form already filled in and continues once you have the role. See [AI agents](https://docs.kubelatch.com/use/ai-agents/).
- The Claude Code plugin now opens the approval or the request page in your browser when an agent's call waits for you in the VS Code extension, where the client does not ask you itself. An option of the plugin turns it off. See [AI agents](https://docs.kubelatch.com/use/ai-agents/).

### Changes

- An access request you file from the link your agent gives you now opens with the reason the agent proposed, which you can change before sending. The audit log records that the request came from an agent.

### Fixes

- The control plane tab of the audit log now says in words when a permission a person received reached their agent's session, where it showed the event's raw name `agent.grant.follow`.

## 0.61.0 (2026-11-11)

### Security

- **Low severity.** kubelatch is built with Go 1.26.11, which fixes a crash in Go's HTTP server when a request body goes over its limit (CVE-2026-97054). We found no request to kubelatch that triggers it; upgrade at your next window.

### New

- In Pro, whoever decides access requests can approve or deny several at once from the Access requests page, all or nothing. An administrator can also deny several join requests at once in Users.
- In Pro, ask to extend a permission of yours from its line on Home, from Your week or from the expiry notice and its e-mail: the form says until when it would last and how far an extension can go.
- In Pro, people ask for a role on a cluster or a namespace for a while, with a reason and a ticket, from Home, `kubelatch request` or the link a 403 now carries; an administrator decides on the request's page, and an environment can grant some roles without approval.
- `kubelatch status` also lists your access requests that still wait for a decision, each with its link.
- The Monday summary counts the week's access requests: approved, granted without approval, denied, expired without a decision and still waiting.
- A permission that came from an access request says on its line who approved it, or that its environment granted it without approval, and whether the request extended it.
- Every permission can carry a ticket beside its reason (the former note), linked with `KUBELATCH_TICKET_URL` and shown in Activity beside each request it let through; in Pro an environment can require a reason and a ticket on the permissions of people and groups.
- In Pro, an administrator names the owners of an environment, a cluster, a namespace or a group. Without being administrators, the owners of a place decide its access requests and manage its permissions, and a group's owners manage its members. They see only what they manage.

## 0.60.1 (2026-11-07)

### Fixes

- In Permissions, the Expired and Revoked tabs show an ended permission on a set as one line that opens into its clusters, as Active does.
- Errors and confirmations write an environment's maximum as a duration in words (1 day, 7 days) instead of 1 d, and the grant form's line on the clusters of a set reads naturally in English.
- When a cluster makes a group privileged that a permission on a set gives, the cluster's error now says `a permission on a set of … gives it` instead of naming a group permission that does not exist.

## 0.60.0 (2026-11-07)

### Before you upgrade

- The hardening policy no longer stops CloudNativePG from managing the chart's database. Apply it again on clusters where you applied it by hand. The operator then applies any pending `Cluster` change, which can restart the database ([details](https://docs.kubelatch.com/operate/upgrade/#the-hardening-policy-and-cloudnativepg)).

### New

- Each cluster can now sit in an [environment](https://docs.kubelatch.com/operate/environments/), such as prod or staging, that an administrator creates and can mark as production, and carry key: value labels. The diagram groups by them, Clusters and Permissions filter by them, Audit by environment, and Home counts sensitive access in production only.
- With Pro, a [permission on a set](https://docs.kubelatch.com/operate/environments/) follows every cluster of an environment or with a label, for accounts or a group. It reaches each cluster only after the checks a grant there passes, never with privileged access, and moves when a cluster or a rule changes.
- With Pro, an [environment](https://docs.kubelatch.com/operate/environments/) sets how long people's permissions may last on its clusters and their default expiry. A stricter rule or a move into a stricter environment shortens what passes it once you confirm, never a bot's. Saved rules keep applying without Pro.

## 0.59.0 (2026-11-04)

### New

- Administrators can enroll a cluster from its page by signing in to their identity provider, when the cluster trusts kubelatch's OIDC client; the cluster kubelatch runs in needs nothing pasted. The chart now mounts that cluster's root CA: set `clusterCA.mount` to `false` to turn it off.

### Changes

- Re-enrolling a cluster with your identity reuses its stored address and CA, a failed enrollment says what was left in the cluster and how to fix it, and the form takes a kubectl context and shows the CA's fingerprint ([Enroll with your identity](https://docs.kubelatch.com/operate/clusters/#enroll-with-your-identity)).

## 0.58.0 (2026-11-01)

### New

- A cluster's Access tab can be searched by account and filtered with the Permissions chips (expiring, with problems, no expiry, cluster-admin); long sections fold.
- A cluster's page shows its latest changes (permissions granted or revoked, its own events) beside its latest requests, and Audit's control plane can be filtered by cluster.
- When a cluster refuses a person's long permission because the cluster gives that name privileged access, its page can replace it with one of 8 h at most, saying first what that person gets in those hours.
- `GET /api/control-events` takes `cluster`: the control-plane events of one cluster, its own and those of the permissions on it.
- Home's Trends has no gaps and links to the new Operations page under Record, which replaces the Expand panel. Its Short-lived credentials figure counts people, bots and AI agents by the credential they used; `GET /api/insights` returns it as `account_access`.

### Changes

- A cluster's page now has three tabs, **Status**, **Access** and **Inside the cluster**, and its header says the same state as **Clusters**. **Needs attention** lists every problem with who it leaves out, by name, since when, and what to do, in the cluster first: see [The cluster's page](https://docs.kubelatch.com/operate/clusters/#the-clusters-page).
- Past six clusters, Permissions opens on a list of clusters by risk, with who has access and until when, and By account beside it. The map fits the screen and sums up the rest; chips and the search narrow every view. By account also removes all of an account's permissions in one step.

## 0.57.0 (2026-10-31)

### New

- The cluster API now says whether a cluster's Kubernetes version is out of support, whether the cluster gives privileged access to everyone, and whether its latest pass is overdue. A cluster kubelatch cannot reach, or whose token it refuses, is reported as such.
- Clusters now draws your platform as a diagram: kubelatch in front, a box per provider with its clusters, and what needs attention first: a security block, a cluster kubelatch cannot reach or whose pass is overdue, then the warnings. The List tab holds the same and is the one phones open.
- Clusters recognises Scaleway Kapsule, Exoscale SKS and OVHcloud Managed Kubernetes on its own, and an administrator can also set Aruba Managed Kubernetes or Talos Linux as a cluster's provider.
- New setting `KUBELATCH_PROVIDER_LOGOS` (`config.providerLogos` in the Helm chart) chooses which provider logos the interface draws: `published` (the default), `all` or `none`.

## 0.56.0 (2026-10-30)

### Security

- **Medium severity.** A grant of `developer`, `admin`, `debugger` or a custom role that runs workloads stops taking effect within seconds when its namespace no longer enforces Pod Security `baseline` or `restricted`, or is deleted, and is back once fixed; the problems card says what to do. Upgrading cuts those already affected.

### New

- Notices reach the verified e-mail of an account's OIDC sign-in when it has no e-mail of its own, and an administrator can set or change an account's e-mail from its page.
- An administrator can send a test e-mail to themselves from My account to check that kubelatch can send mail, and sees what to fix when Resend refuses it.

## 0.55.2 (2026-10-29)

### Fixes

- Slack messages no longer repeat the notice's sentence above the card: it stays as the text of the notification.

## 0.55.1 (2026-10-29)

### Changes

- Webhook messages to Slack and Teams are now cards: a colour per notice, a title, the data in fields and a link to where it is handled. The JSON format only gains the end of the break-glass session.

## 0.55.0 (2026-10-29)

### New

- Pro: webhooks. An administrator adds them on the Edition page and receives each notice (a permission that ends, a break-glass sign-in, a join request, a new version) as a signed POST, in JSON or in the format of Slack or Teams. See [Notifications](https://docs.kubelatch.com/operate/notifications/).

## 0.54.0 (2026-10-28)

### New

- Every break-glass sign-in is now e-mailed at once to every administrator and to the account itself. It cannot be turned off and needs e-mail set up. The administrators also see it in the bell for 12 hours.
- On Mondays at 07:00 UTC each administrator gets a summary by e-mail: the permissions that end in the next 7 days, the join requests waiting, the break-glass sign-ins and the new version. It goes out only when there is something to tell.
- Administrators get the new join requests by e-mail, at most one e-mail an hour each, with a link to Users. It needs e-mail set up.

## 0.53.0 (2026-10-27)

### Changes

- Users, Credentials and CI count with filter chips instead of figures: press one to see what it counts, and share the link. Audit's figures are read-only: filter by result with the Result chips.

### Fixes

- In Permissions, Clear under an empty result now also empties the search when filter chips are pressed, instead of bringing the text back.

## 0.52.0 (2026-10-27)

### New

- The Groups list says what each group gives, to whom and until when, and filters the groups that never end, give nothing, have nobody or expire this week. Deleting a group names who leaves and what they lose.
- The Roles list shows each role's type, where it is assigned, who holds it, its last activity (Pro) and who changed it, and filters unassigned, idle and never-ending roles. Permissions shows the role filter and lets you clear it.

### Fixes

- Deleting a role that only a group grants now lists that group's permission and revokes it, instead of failing with no message.

## 0.51.0 (2026-10-26)

### New

- In **Agents**, the requests kubelatch refuses at once, such as a role above the one the person holds or a request past the 20 that can wait, are now kept, with the reason the agent was given.
- With Pro, the Agents page shows what each agent did in the last 24 hours and which agents are worth a look: a flood of approvals, a sensitive access it did not get, or insisting on what was refused. Administrators get a bell notice for each one that leads to it.

### Changes

- `/api/agents/sessions` now lists every active session, not the latest 200, and gives the ended ones a page at a time when `state` is ended. Scripts that read ended sessions from the plain list must ask for them that way.
- The Agents page now starts with what waits for you, each approval with its countdown, then the agents at work and the recent decisions. It names the agent, such as alice's Claude Code, the confirmation to approve shows the agent's reason, and you can cut several sessions at once.

## 0.50.0 (2026-10-25)

### New

- **Home** is now the day's briefing: administrators see what is pending, the last 24 hours and four trends that open into charts of who does what on each cluster, with the anomalies named; everyone sees their week and their clusters. See [Home](https://docs.kubelatch.com/operate/permissions/#home).
- Every list of permissions reads the same way, one line per permission with who, the role, where, until when and why, and **Permissions** opens on a map of accounts by clusters. See [Grant permissions](https://docs.kubelatch.com/operate/permissions/).

## 0.49.0 (2026-10-23)

### New

- Administrators can now disable several accounts at once from **Users**: tick them, choose **Disable**, and the confirmation lists what each one loses (its credentials, sessions and agent sessions) and takes an optional reason. A batch that would leave no administrator able to sign in is refused and names the account. The edition's seat count updates at once.
- Administrators can now extend several permissions at once. In **Permissions** and on a group's page, tick the permissions, members or group permissions to extend and choose **Extend**: add 7 or 30 days to each one's own date, set one date for all, or remove the end date where the role allows it. The confirmation shows each item's current and new expiry and warns when a date shortens one. A single permission extends from its row menu. A privileged permission keeps its 8-hour limit counted from when it was granted. The **Expiring soon** and **No expiry** figures now filter the list, and the control log shows each batch of extensions as one line.
- The grant form now takes several clusters at once, each with its namespaces, and grants every combination in one go, all or nothing. On a cluster's page, tick namespaces in the **Namespaces** card and choose **Grant in N namespaces** to open the form with them. On a group's page, **Move to another group** takes the members you tick to another group in one step, with that group's checks, and says what each one gains and loses; someone who is already there only leaves the group they came from.
- Administrators can now revoke several permissions at once. In **Permissions**, tick the permissions to remove, a whole section, or everything the filter shows, and revoke them with one confirmation that lists them cluster by cluster and takes an optional reason. On a group's page, remove several members or revoke several group permissions the same way. A batch is all or nothing: if one item cannot go, nothing changes and the error names it. After revoking permissions of one role on one cluster, **Grant again** opens the grant form with them. The control log keeps a row for each item and shows the batch as one line with its reason. It works in Free.
- When a cluster fails to reconcile, its page now explains why in the interface's language, one block per problem, instead of a single English paragraph. Each block names the permissions, group permissions or agent sessions behind the problem and offers the fix: revoke those permissions, open the group, cut the session or update the bootstrap; the full error text is still one click away. The **Clusters** list says how many problems each cluster has and links to them. In **Permissions**, a permission that has no effect because of the 8-hour rule for privileged names is marked **No effect**, the permissions of the people it locks out of that cluster are marked **No access**, and the **No effect** filter lists the first ones so you can revoke them at once. In the API, clusters carry `problems`, an administrator's list of grants carries each one's `effect`, and a failed manual reconcile answers with the number of problems instead of the English text.

### Changes

- Changing the expiry of a disabled account's group membership is now refused, as adding a disabled account to a group already was: enable the account first.

### Fixes

- The permission form says each warning once. When the role needs Pod Security and several chosen namespaces lack it, one warning lists them, each with its label and, when you chose several clusters, its cluster. When a role needs an expiry of 8 hours at most because its namespace is privileged, the warning names the ServiceAccount that makes it so, and the form now checks every namespace you chose, not just the first.
- Extending a group membership to a later date now checks the group's permissions again, as joining does, and is refused when one of them no longer passes, for example because its namespace lost its Pod Security label; a shorter date is not checked.
- When a cluster refuses a role in a privileged namespace, its page now says what makes the namespace privileged: the ServiceAccount, what the cluster lets it do and through which binding. The cluster's error says it too.

## 0.48.0 (2026-10-22)

### Before you upgrade

- Before upgrading, find the permissions that give privileged access, which now need an expiry of 8 hours at most from when they were granted: those of developer, debugger, admin, secrets-reader and the custom roles that run workloads (exec and attach included), read or write Secrets, or write ConfigMaps, on a privileged namespace; those of a native role whose group the cluster gives privileged access; and, on a cluster with an identity template other than the default, those of a person whose name the cluster gives privileged access. A namespace is privileged when it is protected or when one of its ServiceAccounts has privileged access, such as power over the whole cluster, reading every Secret, `edit` in `kube-system` or changing the labels of namespaces, as those of Argo CD, Flux, cert-manager, ingress-nginx or Grafana do; when the cluster gives that to every ServiceAccount, every namespace is ([Privileged namespaces](https://docs.kubelatch.com/concepts/native-sso/#privileged-namespaces)). An expiry can't be shortened: revoke each such permission and grant it again with 8 hours at most. A group permission of one of those roles is refused whatever its expiry: revoke it and grant the role to each person; a permission inherited from a group can't be revoked on its own, so remove the person from the group or revoke the group permission. Otherwise, after the upgrade, a single such permission cuts that access for everyone who shares it, and the cluster shows the cause. Then check **What this cluster knows** on each cluster.

### Security

- **Medium severity.** An administrator could give access with the power of cluster-admin for longer than 8 hours: through a native role whose group the cluster binds to another role with that power, or through a role that runs workloads in a namespace whose ServiceAccounts hold it. kubelatch now reads what the cluster's roles allow and applies the 8-hour rule to every name that gets privileged access, its own roles included, and **What this cluster knows** says which names are privileged and why. If you script the API, the fields that said whether a name is cluster-admin are now `privileged` and `privileged_groups`.

### New

- Each cluster shows its provider (Amazon EKS, Google Kubernetes Engine, Azure Kubernetes Service, DigitalOcean Kubernetes, Red Hat OpenShift, K3s, RKE2 or Kubernetes) on its card and on its page. kubelatch works it out on every reconcile, also for clusters registered before this version, and an administrator can set it by hand on the cluster's page when it guesses wrong. See [Clusters](https://docs.kubelatch.com/operate/clusters/).
- kubelatch now warns people before a permission expires. In its last hour (its last quarter, for a permission shorter than 4 hours), `kubectl` and every Kubernetes client print a warning that says when the access ends, and AI agents get the same sentence through the MCP. The bell shows everyone the permissions that end within 24 hours. With e-mail set up (`KUBELATCH_RESEND_API_KEY`), each person also gets an e-mail 24 hours before the end (a quarter of its duration before, for a permission of two days or less), which they can turn off in **My account**. It all works in Free. See [Notifications](https://docs.kubelatch.com/operate/notifications/).

### Changes

- Invitation and reset links can now be e-mailed in Free too: with `KUBELATCH_RESEND_API_KEY` and `KUBELATCH_MAIL_FROM` set, **Send by e-mail** works in every edition, with the same hourly limits. If a script reads `features` from `GET /api/me`, it no longer lists `email_links`.
- Join requests that were approved, denied, cancelled or expired are deleted once they are older than `KUBELATCH_AUDIT_RETENTION`, as the audit is.

### Fixes

- A burst of join requests from one address no longer blocks sign-ins from it, and the other way round: asking to join has its own limit.
- Saving a cluster's identity template no longer waits while other changes to the cluster are in flight: it saves at once, or answers within two seconds that the cluster is busy and you can try again.

## 0.47.0 (2026-10-21)

### Before you upgrade

- A permission created through the API without `expires_at`, or with `"expires_at": null`, now expires after 30 days, like one made in the web interface; until now it never expired. To create one with no end date, send `"never_expires": true`; sending it together with `expires_at` is refused. Choosing **Never** in the web interface still creates one with no end date; reload the browser tabs that were open before the upgrade, because a page loaded earlier sends **Never** as a 30-day permission. Scripts that relied on the missing field to grant permanent access must add it.

### Security

- **Medium severity.** Someone able to intercept kubelatch's outgoing connections, to your identity provider, GitHub, the mail service or a cluster, could make kubelatch accept a forged certificate issued under a certificate authority that is no longer trusted. This release fixes it; earlier releases are affected.

### New

- The sign-in screen now shows each provider's logo on its button (Google, Microsoft, Okta, Auth0 and GitHub), all with the same weight, so no provider stands out as the preferred one, even when there is only one. kubelatch recognises the provider from `OIDC_ISSUER`; for an issuer on your own domain, set `OIDC_ICON` to `google`, `microsoft`, `okta`, `auth0` or `generic`. In the chart it is `config.oidc.icon`.
- In every form that grants a role, native roles now have their own section, showing the cluster groups each one sends. In a group's permissions, and in the first permission of a domain rule, a native role the group cannot take on the chosen cluster, because one of its groups is bound there to cluster-admin, is disabled with the reason before you pick it, so you no longer find out when you save. A group's permissions list the cluster groups of its native roles, and the detail of a permission says which cluster groups the person enters with and the name they enter the cluster as, or why they have none. See [Grant a native role](https://docs.kubelatch.com/operate/roles/#grant-a-native-role).

### Fixes

- An account that the cluster's identity template can't name, such as one without a verified e-mail on a cluster that names people by it, no longer puts the cluster in error. The cluster stays ready and everyone else keeps working; the cluster's page lists those accounts and the clusters list counts them. Those accounts get a 403 on that cluster, and the cluster's identity preview says why for each. See [Accounts that can't be named](https://docs.kubelatch.com/operate/clusters/#accounts-that-cant-be-named).

## 0.46.1 (2026-10-20)

### Fixes

- When an account signs in through GitHub or your OpenID Connect provider, the dialog for a new linking link now says "Send linking e-mail" on its button instead of "Send reset e-mail".

## 0.46.0 (2026-10-20)

### New

- Native roles give people temporary membership in groups your cluster's own sign-in already knows, with no binding written: the bindings the cluster already has decide what they reach ([Native roles](https://docs.kubelatch.com/operate/roles/#native-roles)). Each cluster can also name people as its SSO does, with an identity template such as `oidc:{email}`, and its page previews the names and flags who can't be named and which names would clash; the default, `user:{login}`, keeps today's names ([Identity in the cluster](https://docs.kubelatch.com/operate/clusters/#identity-in-the-cluster)). When the cluster binds a role's group or a person's name to `cluster-admin`, every permission that gives it needs an expiry of 8 hours at most, checked when granting and again on every reconciliation; such a native role can't be a group permission, and AI agents never receive native roles and keep entering every cluster as `user:<login>`. The cluster's page also lists the groups and users its own bindings name, and the audit detail shows the name each request entered with. Native roles are in every edition and need the current bootstrap manifest ([Update the bootstrap](https://docs.kubelatch.com/operate/clusters/#update-the-bootstrap)).
- With OIDC login, people without an account no longer stop at the login page. Add a domain under Users and whoever signs in with a verified e-mail of that domain gets an account in the group you chose, with an optional expiry for the membership; removing the rule withdraws those memberships and leaves the accounts. Anyone else can ask to join from the page they land on, and an admin approves the request, with a group, a direct permission or nothing, or denies it with a note only admins see. Both respect Free's limit of five people and leave their trail in the control log. Home now walks a newcomer through installing the CLI, getting a permission and a first `kubectl`, ticking each step as it happens. See [Domain access and join requests](https://docs.kubelatch.com/operate/onboarding/). With two or more replicas, finish rolling the new version out to all of them before you change a cluster's identity template or add a domain: until then a replica still on the old version reconciles the same clusters the old way, and the two undo each other's work on every pass.

### Fixes

- Adding people to a group whose permissions include a cluster that doesn't answer now says which group and which cluster, so you know to fix that cluster or remove the group's permission there.

## 0.45.1 (2026-10-18)

### Security

- **High severity. Upgrade now.** Fixes flaws in the server's HTTP and TLS handling through which a client that had not signed in could crash the server, make it use up its memory or CPU, or desynchronise a connection. Every earlier release is affected.

### Fixes

- Signing in with an OpenID Connect provider that signs its ID tokens without a key ID now works, as long as the provider publishes a single signing key.

## 0.45.0 (2026-10-18)

### New

- People can now sign in with your company's identity provider over OpenID Connect: Google Workspace, Microsoft Entra ID, Okta, Keycloak, Authentik, Auth0 or any other provider that publishes its discovery document. Each existing account links itself on its first sign-in when the provider vouches for its e-mail address, the CLI keeps signing in through the browser, and once the provider is configured only break-glass accounts keep a password: flag one before you turn it on. The Helm chart takes the provider under `config.oidc`, and its new `extraEnv` adds variables such as `SSL_CERT_FILE` for a provider behind a private CA. See [OIDC login](https://docs.kubelatch.com/operate/oidc/).

## 0.44.0 (2026-10-17)

### New

- A GitHub Actions workflow now gets its kubelatch credential in one step: `uses: picaportelabs/kubelatch-action@v1` with your kubelatch's URL. The action asks GitHub for the job's token, exchanges it, masks the credential and points `KUBECONFIG` at the kubeconfig. The **Workflow snippet** of the **CI** screen and the example in the repository use it. Workflows with the two `curl` steps keep working, and the manual keeps those steps for organisations that allow only their own actions: [Credentials for GitHub Actions](https://docs.kubelatch.com/use/github-actions/).
- Releases are now signed and carry an SBOM: the checksums file of the binaries, the image and the chart are signed with the key printed in [Verify a release](https://docs.kubelatch.com/operate/verify-release/), the binaries come with a CycloneDX SBOM of the server and of the CLI, and the image carries the server's SBOM as a signed attestation. That page shows how to check each one with cosign.

## 0.43.0 (2026-10-16)

### New

- **Audit** and **My activity** now say which command asked for each request: a row reads `patch deployments/api (shop)` followed by **via rollout restart**, and the requests of one kubectl run fold into a single row with its main request, the command and a button that unfolds them. The detail gains **Command** and **Session**, **More filters** gains **Command**, and a row's menu **Only this session**. The command is what kubectl itself declares with every request (kubectl 1.22 or later; always from 1.35); helm, k9s, Lens and kubectl plugins declare none, and their rows stay as they were. Nothing to configure: [Audit and retention](https://docs.kubelatch.com/operate/audit/#where-the-command-comes-from).

## 0.42.0 (2026-10-15)

### Changes

- On a phone, **My access** on **Home** now shows one folded block per cluster, with how many permissions each holds; tap a cluster's header to see its permissions. With permissions on a single cluster the block arrives open. The context to copy and **Kubeconfig** stay visible on every block.
- The local tutorial's `docker-compose.yaml` no longer carries a default version: it runs the release in `KUBELATCH_VERSION`, which step 2 of [Try it locally](https://docs.kubelatch.com/getting-started/local/) now also writes to `.env`, so the server always matches the CLI you downloaded. If you download the new file into a tutorial directory you already have, add that `.env` (`KUBELATCH_VERSION=` and your version) next to it.

## 0.41.0 (2026-10-15)

### New

- In **Agents**, pending approvals can be decided several at a time: tick the rows and approve or deny them with one confirmation. A batch of approvals holds writes of one shape only (the same agent, cluster, tool, resource and namespace), so it reads as one sentence; anything else is still approved one by one, with its diff. The audit records each decision with the batch it was taken in.

## 0.40.0 (2026-10-14)

### New

- When a new version is out, the **Version** row in **Edition** links to what changed in it with **What's new**, next to **How to upgrade**. From this version on, the notes of each release are in [Releases](https://docs.kubelatch.com/releases/), in English and Spanish.
