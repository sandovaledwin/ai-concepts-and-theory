---
title: "4 Types of AI Agent Loops: From Human-Led to Autonomous"
source: "https://www.youtube.com/watch?v=4LINhsEZEDI"
author: "IBM Technology"
published: 2026-11-26
type: raw-reference
tags:
  - youtube-transcript
  - video
---

# 4 Types of AI Agent Loops: From Human-Led to Autonomous

**Source:** [https://www.youtube.com/watch?v=4LINhsEZEDI](https://www.youtube.com/watch?v=4LINhsEZEDI)  
**Channel:** IBM Technology  
**Video ID:** `4LINhsEZEDI`  

## Transcript

AI agents work autonomously, and they do so using loops. But the level of autonomy and the form of the loop, well they can differ. So let's take a look at four types of agentic loop and why you might opt for each one. So at a high level, all agentic loops, they share the same basic patterns. So we have an agent and the agent takes in a goal. That is the goal it's going to meet. Then, it performs an action to help it achieve that goal.

It might be something like editing a file, or maybe running a command. But next stage in the loop is really that it observes what comes back from the action, so what happened? Maybe like reading some of the output. And then, the next stage in the loop is that it adjusts based upon what it has observed, and it kind of goes round and round again until the job is done. So two things about that. Who sets the goal? And who decides when the loop's done?

When the goal is achieved? Well, it's often a human, a human in the loop, so to speak. Not always, but often. So let me introduce the first of the agentic loops I want to cover, the interactive loop. So, the interactive loop is this loop cycle, where human involvement is going to be added in, in two places. So first of all, we have a human here at the start, and the human's job at the start is to set the goal.

What do we want the loop to achieve? So the human sets the goal. Now, in practice, what this means is the human types in a prompt specifying what they want, and the human judges at the end as well. So we've got another human step here, where the human judges what has been produced. And they look at this to see. Is the job done? What came back? Is the goal achieved? So if the goal was to upgrade library X, then if the upgrade happened then, well, the human would judge the loop as being done.

If it wasn't, or if there's more to do, the human is going type the next prompt and round we go again. So the agent runs inside of the loop, and a person controls when the loop starts, and when the loop ends. So if the task is a bit fuzzy, or there's not really a measurable finish line, an interactive loop with a person controlling start and stop conditions is probably a good idea. but, the interactive loop is hard to scale when the job is basically doing the same thing over and over again.

Well, these poor humans will have a lot of judgments to make. So what if we handed that judging job off to the AI? Well, that's the second type of loop, the delegated loop. The human still sets the goal, but the goal comes with a little extra here. The goal comes with a stopping condition. Simply when should the loop actually be done. So, a goal isn't going be upgrade library X, it's going to be something a bit more specific, like upgrade the out of date libraries and stop when the build turns green.

Now, at the end of the loop, we now have a check that we go to after adjust and the check is going to judge this stopping condition. And it's an AI check. So every time the agent thinks it's finished after this adjust stage, the check is run. And if it fails, then the agent will go round the loop again. And if it passes, the loop now exits comes out of the check because we think the goal has been completed, and now it goes to another stage.

Basically, the result comes back and it's provided for a human to review the result of that job. So the delegated loop here delegates the judging away from a human until it's time to review the finished work. So like go off and do that task I sent you Mr. Agent, and, uh, let me know when you're done, then I'll see how well you did. But a delegated loop still has a human setting the goal and starting the loop.

So what if we handed that off as well? Well, that's the third loop. The scheduled loop. Most everything from the delegated loop stays the same in the, there's a check that's going to judge the stopping condition. And the result comes back to a human to review. But what does change here, is how this loop gets started. Because the thing that starts it now is not a person, it's a clock, basically. It's a human writing a goal once, something like find any out-of-date libraries and upgrade them, and then a schedule is going to run it, say, every night.

So a scheduled loop suits work that goes stale over time, like libraries going out of date. But it's also really good for work that needs doing recurrently. The human's job is to read what comes back, and when this loop stops being useful to then, we'll cancel the loop when we don't need to keep scheduling it anymore, or to adjust the schedule as needed. So now the clock starts in place of a person having to kick the loop off, but there's still a human reviewing every result.

Yeah, what if we handed that one off as well? Well then we have the fourth type of loop, the event-driven loop. And a couple of things change here. So first, the clock is replaced with something else, it's replaced with an event. So the loop only runs when something happens. An event, like a pull request has been opened. And each event is going to kick off its own run of the loop with the goal tailored to whatever the event was about.

Now there's still an AI-powered check to decide when that run is done, but now the human review at the end has gone away, and it's replaced with an AI option. Basically another agent, a reviewer agent that now does the checking. Now this is a second agent with its own fresh context, maybe powered by a different AI model, and it looks over the finished work before it moves on. Now, if it approves, the work is done, so we can say the loop is complete, and if there's still more to do, we're in the not done stage and we would go back around the loop again. The loop gets restarted.

And if the reviewer agent isn't sure what to do, if it doesn't know if it's done or not done, well, then that's when we go to a human review stage. So at this point, the human will only see certain cases to review. They will effectively only see exceptions at this point. So this is the most autonomous of the four. It's still got a review step, but it's usually an agent doing most of the reviews that are not the exception cases.

So that's for agentic loops, an interactive loop, a human starts the loop and judges every turn. A delegated loop keeps the human at the start, but a check does the judging. A scheduled loop has a clock to start it, and an event-driven loop is started by whatever just happened with an agent reviewing the result. Which agentic loops you running today? Let me know in the comments!
