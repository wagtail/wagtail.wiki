See GitHub’s [Working with saved replies](https://docs.github.com/en/get-started/writing-on-github/working-with-saved-replies). We provide stock replies for different common triage scenarios:

## Issue triage

### Support request

```
Hi @... - please use [Stack Overflow or the #support channel in the Wagtail Slack](https://docs.wagtail.io/en/stable/support.html) for support queries.
```

### Reproduction

#### No steps to reproduce

```
Hi @... - thanks for the report. Unfortunately this doesn't give us enough information to investigate the issue - we need to know specific steps that will reproduce this error starting from a fresh Wagtail instance. Without these there's no way for us to tell if this is really a bug in Wagtail, some other component of your project, or user error.

If you're able to replicate this bug on a newly-created Wagtail project, please open a new issue, being sure to fill in all of the details as requested on the issue template.

If you need help troubleshooting an issue that occurs on your existing project, you may be able to get assistance on [our support channels](https://docs.wagtail.io/en/stable/support.html).
```

#### Steps to reproduce seem suspicious

```
Thanks for the report, @. Just to confirm: have you been able to reproduce this error by following the 'Steps to Reproduce' on a completely new site created with `wagtail start my_project`, or does it only occur on your existing project? (Often, we find that errors like this are caused by something the developer has previously done on their project, such as deleting a page model - in this case, we need to know the full sequence of events before we can investigate.)
```

##### Unable to replicate

```
Thanks for the report @...! However, I'm unable to replicate this issue as described. I followed these steps, starting from a fresh Wagtail instance:

*

I'll close this for now, but if you can provide a set of steps that reproduce the problem, we'll be happy to reopen and investigate further.
```

### No response to "needs info"

```
I'll close this issue for now, as we need more details before we can investigate further - we'll be happy to reopen if you can provide the requested info. Thanks!
```

## Issue comments triage

### "Please assign me this issue"

See also [Why you shouldn't ask to be assigned an issue](https://github.com/wagtail/wagtail/wiki/Why-you-shouldn't-ask-to-be-assigned-an-issue).

```
Thanks for your interest @...! You are welcome to work on any issue that isn't already being worked on - you don't have to ask to be assigned. Please see https://github.com/wagtail/wagtail/wiki/Why-you-shouldn't-ask-to-be-assigned-an-issue
```

### Claiming an issue with an existing PR

```
Thanks for your interest @...! There is already an open pull request for this issue (#...) - I'd recommend reading the full discussion above and checking the linked issues / PRs before claiming an issue. However, you're welcome to help out by reviewing and testing the existing PR locally.
```

## PR triage

### Duplicate PR

```
Hi @... - thanks for the contribution! However, there is already an open PR for this (#...), so I'll close this as a duplicate.

I'd recommend reading https://docs.wagtail.org/en/latest/contributing/first_contribution_guide.html, particularly point 6. Best of luck for your future contributions!
```

### AI slop

```
It's now clear that you're submitting work produced by an AI assistant, without disclosing it or making any attempt to verify or understand the changes yourself. This violates [our AI usage guidelines](https://docs.wagtail.org/en/latest/contributing/general_guidelines.html#use-of-generative-ai) and wastes the time of Wagtail's maintainers.

Please stop this, or you will be banned from this organisation.
```
