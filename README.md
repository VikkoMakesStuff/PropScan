<div align="center">
  
# PropScan
### A library to know everything about your instances, without headache. 🔍
</div>

## Introduction

Last year, we saw the release of a new service named ReflectionService, that allows one to fetch every property, method, and event from a class.

As useful as it may be, I quickly noticed that using it wasn't always convenient, mostly due to the following:
- **It fetches EVERYTHING:** :GetPropertiesOfClass() will return many properties, including some that are deprecated, hidden, or simply not functional. This is an extra challenge to handle in code, and that can cause errors.
- **It returns more than you need:** ReflectionService will return much information about your properties, that you might not need. So if you just want to get a part's properties, then you'll end up having to write many lines of code for such a simple thing.
- **Low reusability potential:** this service only grants you a few methods, that you would call many times to know one single thing (such as whether a property awaits a ContentId). This is really likely to create a lot of lag.

I have often faced these issues with ReflectionService, and that's why, approximately a year ago, I decided to make this library named PropScan to fill the gap.

PropScan is meant to be very simple. It returns a simple result, and caches it in a table so it won't have to call back ReflectionService next time you need it.

This can be extremely handy for a bunch of features in your resources, to the point that I currently use this module in three projects. :>

## What's inside

PropScan brings the following to your project:
- Easy property fetching: using .GetPropertiesOfClass returns every relevant property (no deprecated or hidden properties), in a simple table. This is completely sufficient for most use cases.
- Cached results: PropScan tries to do things only once. This means that you can easily call methods many times, without causing as much lag as with ReflectionService.
- Useful functions at a single line away: you can get an object's custom properties, a property's type, and even see if multiple objects have the same property/properties.

This is not over: PropScan will probably fulfill a progressively more important position in my projects, and will keep getting new features over time. Feel free to make an issue if there's anything you want to see added!
