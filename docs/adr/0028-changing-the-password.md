# ADR-0028: Changing the password while signed in

- **Status:** Accepted
- **Date:** 2026-11-27
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

Neither the web app nor the app has a way to change the password while signed in: only “I forgot
my password”, which requires signing out and waiting for an email (#162, #163). The session library
already has `POST /api/auth/change-password`, with the current password, and the platform already
applies its policy to the new one. What is left to decide is what happens to the person's other
sessions and what is offered to whoever has no password because they sign in with another service
or with a passkey.

When it is reset with the link from the email, the platform closes all the sessions.

## Options considered

### The other sessions

- **Always close them.** For: if someone else had the password, they are signed out. Against:
  changing it from the web app also closes the app on the phone, even when there is no need.
- **The person chooses, with the checkbox checked by default.** For: the safe choice is the one
  that comes set, and whoever only wants another password does not lose their other sessions.
  Against: one more checkbox on the screen.
- **Leave them open.** For: nothing is closed. Against: whoever changes the password because
  another person knows it still has that person signed in.

### Whoever has no password

- **Explain how to create one with “I forgot my password”.** For: there is nothing new. Against:
  they have to sign out to do it.
- **A button that sends the link to their email.** For: they do it from their profile, and the
  link proves that the email is theirs. The reset link already creates the password for whoever
  has none. Against: on a platform without email the link does not arrive, as today with “I forgot
  my password”.
- **Show them nothing.** For: the simplest. Against: they do not find out that they can have one.

## Decision

- **The other sessions:** the person chooses with “Sign out on your other devices”, checked by
  default. The client sends it in `revokeOtherSessions`. The session the change is made from stays
  open: if the others are closed, the platform gives it a new one in the response.
- **Whoever has no password** (`me.user.hasPassword` false): a button sends to their email the
  link of `POST /api/auth/request-password-reset`, which creates the password when it is used.
- **The email notification** that the password changed goes separately (#164).

## Consequences

- The platform's tests cover the change with the current one, that a wrong current one changes
  nothing, the policy, that the other sessions are closed or not as requested and that whoever has
  no password creates it with the link.
- The app saves the new session that arrives when the others are closed: it already saves every
  session cookie the platform gives it.
- Resetting with the link still closes all the sessions.
