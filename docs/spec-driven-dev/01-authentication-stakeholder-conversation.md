# Stakeholder Conversation: Adding Authentication to PetClinic

**Participants**
- **Stakeholder**: Clinic Operations Manager (business owner of PetClinic)
- **Dev**: Developer / analyst on the PetClinic team

---

## 1. The Problem

**Dev:** Thanks for making time. What's driving the need for authentication?

**Stakeholder:** Right now the app is wide open. Anyone with the link can see every owner's name, address and phone number, and edit anything. Our insurer and our data protection officer have both asked us to fix it.

**Dev:** So the goal is that only clinic staff can use the application. How will you know it worked?

**Stakeholder:** Anonymous visitors see no data at all. Not on the website, and not if they call the backend directly.

---

## 2. Scope

**Dev:** Authentication can grow quickly: registration, password reset, roles, single sign-on, two-factor… What do you want for this first release?

**Stakeholder:** Keep it simple. A login page with username and password. Everyone who logs in can do what they can do today.

**Dev:** So these are out of scope: self-registration, password reset, roles, single sign-on and two-factor.

**Stakeholder:** Correct. Maybe later.

**Dev:** And how are accounts created? We have no registration screen.

**Stakeholder:** We have about 15 staff and add or remove someone a few times a year. IT can create accounts directly.

**Dev:** Then accounts will come from a seed script or configuration, with passwords stored hashed, never in plain text. For test environments I'd add a documented sample user, which never goes to production.

**Stakeholder:** Fine. IT must set real passwords before go-live. Please put that in the release notes.

---

## 3. The Login Page

**Dev:** I'm thinking of a username field, a masked password field and a "Log in" button, with the clinic logo and app name on top. Anything else?

**Stakeholder:** No "Remember me" and no "Sign up" link. But pressing Enter must submit the form. Our receptionists hate reaching for the mouse.

**Dev:** On wrong credentials, we show "Invalid username or password" and stay on the page. I'd keep the message generic so it doesn't reveal which part was wrong.

**Stakeholder:** Good. And if they leave a field empty, tell them it's required.

**Dev:** After a successful login, where do they land?

**Stakeholder:** The home page, like today.

---

## 4. Protecting Everything

**Dev:** You said "all endpoints should be protected." I understand that as both the pages and the backend API, with only login excluded.

**Stakeholder:** Yes. If someone skips the website and calls the data directly, they must be refused too.

**Dev:** So an anonymous API call gets a `401` with no data. An anonymous visitor on any page is redirected to the login page. What about the API documentation (Swagger UI) and the technical health check that monitoring uses?

**Stakeholder:** Protect the docs, since they reveal how our system works. The health check can stay open if it returns nothing sensitive.

**Dev:** Agreed. I'll record the health check as an explicit exception.

---

## 5. Logout

**Dev:** And logout?

**Stakeholder:** A "Log out" button on the right side of the menu bar, on every page. People share computers at the front desk, so it must always be one click away.

**Dev:** On the login page, we'd show only the logo and app name, with no menu items and no logout button.

**Stakeholder:** Yes. Clicking "Log out" takes you to the login page straight away, with no confirmation popup. Afterwards, the browser's Back button must not show previous pages.

---

## 6. Delivery

**Dev:** Should we split this into several stories?

**Stakeholder:** I don't mind, as long as production is never half-protected. No release where the login exists but the data is still reachable.

**Dev:** Then login and "protect all endpoints" must ship together, because protecting the API without a login page would lock everyone out. Logout can be its own story, but in the same release.

**Stakeholder:** Fine.

---

## 7. Summary

**Dev:** Let me read it back.

**In scope**
1. Login page with logo, app name, username, masked password and "Log in" button; Enter submits.
2. Generic error on wrong credentials; "required" message on empty fields.
3. After login, the user lands on the home page.
4. Every API endpoint and every page requires login, except the login page/endpoint and the health check. Anonymous API calls get `401`; anonymous page visits go to the login page.
5. Swagger UI is protected.
6. "Log out" button on the right of the menu bar on every page (not on the login page); redirects to the login page, no confirmation, session ended.
7. Passwords hashed; accounts from a seed script; a sample user in non-production only.

**Out of scope:** self-registration, password reset, roles, SSO, two-factor, "Remember me".

**Follow-up:** IT sets real production passwords before go-live (add to release notes). Login, protection and logout ship in the same release.

**Stakeholder:** That's it. Go ahead and write the stories.

**Dev:** Will do, following the story writing guide, and I'll send you the drafts for review.
