Shifting hand-wave math + testing -> plotted metrics for strategy

These are for reference, and peace of mind, and because it makes me look good. Nothing is final.

Dawdle -- Override Jungling for standing ahead of pushes when winning the match or late, and there is an alive advantage
![dawdle_no_jungle_just_push-graph](https://user-images.githubusercontent.com/1460944/230143172-6c22d95b-c8f9-4f71-8354-aa2aee392e34.png)
Where GameLateOrWinningFactor ~= 1 when the match is even and it is 26 minutes. ~= 2 at 52 minutes.

The loss of StandAheadOfPushFactor towards high GameLateOrWinningFactor will actually be based on avg team level, to prevent a winning, snowballing team from becoming degenerate, and griefing with ganks rather than taking objectives.