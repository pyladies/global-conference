---
title: "Sprint Project Management"
meta_title: "Sprint Project Management"
description: "How organizers add sprint projects in the portal and get them onto the conference schedule"
draft: false
weight: 9
section: "volunteers"
---

# Sprint project management

There are two ways to get a new sprint project onto the schedule. Choose whichever works for you
and the sprint lead.

1. **The sprint lead proposes it.** Send the sprint lead to the
   [Sprints guide for sprint project leads](/docs/speakers/sprints_guide#as-sprint-project-lead), which
   walks them through proposing their project on the portal's propose page, choosing **Sprint**
   as the kind of session. You then need to **approve** the proposal.
2. **You add it directly.** If you already have the sprint lead's name and email address, create
   the sprint yourself and go through the speaker invitation process. Because you invited them,
   there is nothing to approve: the session is confirmed automatically once they accept your
   invitation.

## Way 1: the sprint lead proposes it

Once the proposal is in, go to **Proposals** in the Organize sidebar and choose **Approve** on the
sprint. Approving also confirms the session: it moves to **Confirmed** on its own, and the sprint
lead gets an email saying their session is in. See
[Speakers who propose](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/#speakers-who-propose) in the portal docs.

![The Proposals page in the PyLadiesCon portal, with Approve and Not this time buttons](/images/docs/sprints/portal-proposals.png)

## Way 2: you add it directly

Create the session in the portal with **Sprint** as the type, add the sprint lead as a presenter
with their name and email address, and send them the invitation. The portal docs on
[inviting speakers](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/) walk through
[creating the session](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/#1-create-the-session),
[adding the presenter](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/#2-add-the-presenter) and
[sending the invitation](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/#3-send-the-invitation).

When the sprint lead accepts the invitation, the session becomes **Confirmed**.

## Putting the sprint on the schedule

Whichever way the sprint came in, once its session is **Confirmed**:

1. **Create a new room for the sprint.** Go to **Rooms** in the Organize sidebar and click
   **Add room**. Each sprint project gets its own room, usually the project's Discord channel.

   ![The Rooms page in the PyLadiesCon portal](/images/docs/sprints/portal-rooms.png)

   Fill in the room's name (for example, the Discord channel name), choose the **Kind** that
   matches the Discord channel (for example **Text** for a text channel), then add the link to
   the Discord channel and the Discord channel id, and click **Save**.

   ![The New room form in the PyLadiesCon portal](/images/docs/sprints/portal-new-room.png)

   **Getting the Discord channel id and link.** Discord only shows the channel id once Developer
   Mode is on:

   1. In Discord, open **User Settings** (the gear icon next to your name), go to **Advanced**,
      and turn on **Developer Mode**.
   2. Right-click the sprint's channel in the server's channel list (on mobile, long-press it).
   3. Choose **Copy Channel ID** and paste it into **Discord channel id**. It is a long number,
      such as `1234567890123456789`.
   4. For the **Link**, choose **Copy Link** from the same menu. It looks like
      `https://discord.com/channels/<server id>/<channel id>`.

2. **Schedule the sprint** in the new sprint room. Sprints start on **Monday at 3pm UTC** and
   run for **480 minutes**. See [Build the grid](https://pyladiescon-portal-docs.netlify.app/user/organizer_schedule/#build-the-grid) in the
   portal docs.
3. **Confirm the schedule.** On the schedule page, choose **Confirm schedule**. This tells the
   sprint lead their time, and is what lets the session be published. See
   [Confirm the schedule](https://pyladiescon-portal-docs.netlify.app/user/organizer_schedule/#confirm-the-schedule) in the portal docs,
   which includes a short video tutorial.
4. **Publish the schedule.** Go to **Publishing**, tick the sprint and choose **Save**. See
   [Publish the program](https://pyladiescon-portal-docs.netlify.app/user/organizer_schedule/#publish-the-program) in the portal docs, which
   also has a video tutorial.
5. **Wait for the website to update.** Within 15 minutes, the schedule is automatically
   published on the main conference website.

## When a sprint has more than one lead

A sprint project can have several leads, for example a few maintainers of the same project.
Only one of them needs to propose it or be invited first. To add the others:

1. Open the sprint's session page in the portal.
2. In the **Presenters** box, under **Add presenter**, pick the person from the list and choose
   **Add**. If they are not in the portal yet, choose **New presenter** instead and fill in their
   details.
3. Send them the invitation to the sprint session. Adding someone does not notify them on its
   own: they get their email and checklist once they are invited and accept. The exception is
   someone who already accepted a general invitation to the conference, who is confirmed on the
   sprint as soon as you add them.

**Required to confirm the session** is ticked by default when you add a presenter. If you add a
co-lead before the session is confirmed, the session waits until every required lead has
accepted. For a co-lead who shouldn't hold up the sprint, untick **Required to confirm the
session** in their row on the session page and choose **Save**.

The portal docs on
[adding the presenter](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/#2-add-the-presenter)
and
[sending the invitation](https://pyladiescon-portal-docs.netlify.app/user/organizer_invite_speakers/#3-send-the-invitation)
cover these steps in detail.
