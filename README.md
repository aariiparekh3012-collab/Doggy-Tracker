# Street dog tracker

One place for the street dogs in a neighbourhood. Anyone can log the dogs they see, and post rescue requests, feeding rounds, vaccination and sterilisation drives and other announcements, then filter everything by area.

## Why I'm building it

I care deeply about protecting street dogs from cruelty. Today, information about them is scattered across WhatsApp groups, social media and word of mouth. That makes it hard to coordinate care, or to respond quickly when a dog needs help. Dog welfare foundations, feeders, volunteers and ordinary citizens could all use one shared place instead.

## What it does

- **Board:** post rescue requests, feeding rounds, drives and announcements for an area. Filter by area and type, and mark a post closed once a dog is rescued or a drive is over.
- **Dogs:** log each dog with its area, landmark, sterilisation status, rabies vaccine date, photo and notes.
- **Filters:** find dogs that need help, such as those not sterilised, with no or an overdue vaccine, or injured or sick.
- **By area:** see which areas need help most, measured against the 70% rabies vaccination share the WHO advises.
- **Export:** copy the dog list as CSV.

## How it works

It's a single `index.html` with plain HTML, CSS and JavaScript, and no build step or dependencies. This prototype saves data in the visitor's own browser (localStorage), so each visitor sees their own copy. It starts with a few example dogs and posts, marked Example, which can be removed with one button.

To run it locally, open `index.html` in a browser.

## What's next

- Talk to dog welfare foundations, feeders and residents to check the problem is as real as I think.
- Add a shared database, so everyone in an area sees the same dogs and posts.
- Shape the board around what users tell me, such as alerts for a chosen area.
