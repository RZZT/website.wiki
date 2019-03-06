Minutes are records of meetings and decisions. They are similar to [posts](posts) because they are ordered by date.

Minutes come in two forms:

- minutes of meetings; and
- minutes of decisions without meetings.

All minutes are listed by date at [rzzt.io/minutes/](https://rzzt.io/minutes/).

## Making a minute

Minutes are made by creating a Markdown file in the `_minutes` directory:

```
website/_minutes/YYYY-MM-DD-title.markdown
```

Current practice is to use one of the following file name formats (or similar):

- `YYYY-MM-DD-directors-meeting.markdown`
- `YYYY-MM-DD-general-meeting.markdown`
- `YYYY-MM-DD-decision-without-meeting.markdown`

The file name will determine its URL on the website, but otherwise any appropriate file name may be used.

Each page will be located at:

- `rzzt.io/minutes/YYYY-MM-DD-file-name.html`.

## Meeting minutes frontmatter

The minutes of a meeting require _frontmatter_ at the start of the file to determine much of its content and formatting. This is in YAML format and will typically look like this:

```
---
layout: meeting
title: "Meeting Title"
date: YYYY-MM-DD HH:MM
body: "Name of Group"
location: "Meeting Location"
directors:
- Director 1
- Director 2
- Director 3
secretary:
- Secretary
members:
- Member 1
- Member 2
- Member 3
apologies:
- Person 1
- Person 2
- Person 3
quorum: "satisfied"
chair: "Chair"
notice: "given" or "dispensed" or "urgent"
agenda:
- Item 1
- Item 2
- Item 3
next-meeting: YYYY-MM-DD HH:MM
close-meeting: YYYY-MM-DD HH:MM
---
```

Note that rarely would this much data be necessary for a single meeting. Elements can be omitted where they are not applicable. The following rules apply:

- All dates and times _must_ be the relevant date and time in UTC±0.
- If the meeting is a Directors' meeting use `body: "Members"`.
- If the meeting is a general meeting use `body: "Members"`.
- The meeting is online use `location: "online via [platform]"`
- If the meeting is offline use `location: "at [place]"`.
- Use `directors:`, `secretary:` and `members:` to group the attendees appropriately. These can be omitted if there are no attendees that belong to the group (for example, no members attended).
- Use `apologies:` to list people who gave advance notice that they could not attend. This will typically only be used where there is an expectation that the person would attend the meeting.
- If quorum has been satisfied (that is, the number of attendees required for the meeting to be valid has been met) use `quorum: "satisfed"`. Omit it otherwise.
- Use `chair: "Name of Chair"` to specify the name of the person appointed chair of the meeting.
- If the ordinarily required notice of the meeting has been given use `notice: "given"`.
- If the ordinarily required notice period has been dispensed with by agreement use `notice: "dispensed".
- If the ordinarily required notice period has been dispensed with due to urgency use `notice: "urgent`.
- List agenda items using `agenda:`. Each agenda item should match the headings in the minute content. For example, `- change of registered address` should match the heading `## Change of registered address`. This is not case-sensitive.
- If the relevant body has set a date and time for the next meeting use `next-meeting: YYYY-MM-DD HH:MM`.
- Specify the date and time the meeting was closed using `close-meeting: YYYY-MM-DD HH:MM`.

## Meeting minute content

Minute content begins after the YAML frontmatter and is written using Markdown syntax. It is not necessary to include headings for introductory matters (agenda, attendance, quorum, appointment of chair, date and time of meeting, and so on). Each agenda item should have a separate heading that matches the agenda item. The below is an example of minutes for a Directors' meeting:

```
---
layout: meeting
title: "Directors' meeting"
date: 2018-01-01 12:00
body: "Directors"
location: "online via IRC"
directors:
- Ipsum Malesuada
- Elit Ornare
apologies:
- Commodo Fusce
quorum: "satisfied"
chair: "Ipsum Malesuada"
notice: "given"
agenda:
- Bibendum porta ridiculus
- Sollicitudin fusce
next-meeting: 2018-01-08 14:00
close-meeting: 2018-01-01 12:30
---

## Bibendum porta ridiculus

**The Directors decided** etiam porta sem malesuada magna mollis euismod.

Praesent commodo cursus magna, vel scelerisque nisl consectetur et. Aenean lacinia bibendum nulla sed consectetur.

## Sollicitudin fusce

**The Directors decided** donec ullamcorper nulla non metus auctor fringilla.

Morbi leo risus, porta ac consectetur ac, vestibulum at eros. Maecenas faucibus mollis interdum. Lorem ipsum dolor sit amet, consectetur adipiscing elit.
```

## Decision minute frontmatter

Every minute of a decision requires _frontmatter_ at the start of the file to determine much of its content and formatting. This is in YAML format and will typically look like this:

```
---
layout: decision
body: "Name of Group"
title: "Minute Title"
date: YYYY-MM-DD HH:MM
---
```

## Decision minute content

Minute content begins after the YAML frontmatter and is written using Markdown syntax. It should be prefixed with 'To' followed by the content of the decision:


```
---
layout: decision
body: "Name of Group"
title: "Minute Title"
date: YYYY-MM-DD HH:MM
---

To adopt the duis mollis, est non commodo luctus.
```