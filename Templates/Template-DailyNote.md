---
creation date: <% tp.file.creation_date("YYYY-MMM-DD HH:mm:ss") %>
last modified:
    - <% tp.file.last_modified_date("dddd YYYY-MMM-DD HH:mm:ss") %>
tags:
    - diary/dailyNote
---

# Day: <% moment().diff('1998-01-07', 'days') %>
## <% tp.date.now("dddd  DD-MMM-YYYY  HH:MM:SS") %>
## Planner
<%* 
let dayOfWeek = tp.date.now("dddd");
	    //tR += "- [ ] 08:00 - 09:00\n";
	if (dayOfWeek === "Monday") {
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
	    tR += "- [ ] 08:30 - Shower\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
	else if (dayOfWeek === "Tuesday") {
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
	    tR += "- [ ] 08:30 - Shower\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
	else if (dayOfWeek === "Wednesday") {
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
	    tR += "- [ ] 08:30 - Shower\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
	else if (dayOfWeek === "Thursday") {
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
	    tR += "- [ ] 08:30 - Shower\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
		tR += "- [ ] 19:00 - 23:00 Critical Roll\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
	else if (dayOfWeek === "Friday") {
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
	    tR += "- [ ] 08:30 - Shower\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
	else if (dayOfWeek === "Saturday") {
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
	    tR += "- [ ] 08:30 - Shower\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
	else if (dayOfWeek === "Sunday") {
		// Field Day
	    tR += "- [ ] 07:30 - Wake\n";
	    tR += "- [ ] 07:35 - Run\n";
	    tR += "- [ ] 08:00 - Fitness\n";
		tR += "- [ ] 08:30 - Load Laundry\n";
	    tR += "- [ ] 08:30 - Shower\n";
		tR += "- [ ] 08:40 - Vacuum\n";
		tR += "- [ ] 08:40 - Clean Bathroom\n";
		tR += "- [ ] 08:40 - Trim Flowers\n";
		tR += "- [ ] 08:40 - Check Mail\n";
	    tR += "- [ ] 09:00 - Breakfast & Chess\n";
		tR += "- [ ] 10:00 - Load Dishwasher\n";
	    tR += "- [ ] 17:30 - 18:00 Cooking\n";
	    tR += "- [ ] 18:00 - 19:00 Dinner\n";
	    tR += "- [ ] 21:00 - Diary\n";
	    tR += "- [ ] 21:30 - Bed\n";
	}
%>

## Daily Tasks
- [ ] [monkeytype](https://monkeytype.com/)
- [ ] [Doulingo](https://www.duolingo.com/learn)
- [ ] [leetcode](https://leetcode.com/problemset/)
- [ ] [Craigslist](https://portland.craigslist.org/)

## Notes
