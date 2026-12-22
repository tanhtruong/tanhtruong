# Hi, I'm Anh Tuan

I'm a software engineer in Aalborg, Denmark. I work mostly with React, TypeScript, C# and .NET. Outside work, I run and write a fair bit of Python. The two hobbies tend to overlap.

## [makerundev](https://github.com/tanhtruong/makerundev)

I built makerundev so I could analyse my own running data locally. The Python library turns FIT, GPX and TCX files into a common format, so the command line and the web app can use the same calculations.

If Garmin and Strava disagree about how far I ran, how do I know they're talking about the same run? I compare the start times and distances. When the two records match, I keep the original watch data and link it to Strava. That way, a 10 km run still counts as 10 km, however much I'd like the extra mileage.

[Read the matching logic](https://github.com/tanhtruong/makerundev/blob/main/apps/server/src/makerundev_server/matching.py) · [See the design decision](https://github.com/tanhtruong/makerundev/blob/main/docs/adr/0006-strava-sync.md)

## [Lumen](https://lumen.truonglabs.com/)

I got tired of running the same routes every winter, so I built a map of running routes around Aalborg with a focus on street lighting.

[Try the 4.8 km loop through Kildeparken](https://lumen.truonglabs.com/routes/kildeparken-og-ny-kaervej). It starts at Aalborg Station by default. Tap somewhere else on the loop to move the start, then download the GPX file.

[Find me on LinkedIn](https://www.linkedin.com/in/tanhtruong/)
