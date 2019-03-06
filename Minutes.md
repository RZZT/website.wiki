Minutes are records of meetings and decisions. They are similar to [posts](posts) because they are ordered by date.

Minutes come in two forms:

- minutes of meetings; and
- minutes of decisions without meetings.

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

## Meeting minute frontmatter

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

## Decision minute frontmatter