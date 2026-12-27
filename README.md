# Month-End Variance Bridge

Split a margin miss into volume, mix, price and cost, with a draft comment.

![Screenshot of the app](docs/screenshot.png)

**All the data is made up.** No employer data is used anywhere.

## Problem

Saying "margin is $40,000 under budget" starts the conversation. The next question is always why, and total sales can look fine while the mix underneath gets worse.

## Why I built it

I wanted a bridge where every dollar lands in one step and the steps always add up, by product and in total.

## Live demo

[Open the app](https://abishekrajeshh.github.io/month-end-variance-bridge/)

## What it does

- Upload or paste your rows, or use the sample.
- See the steps from budget to actual, and which product caused each one.
- Get a draft comment with the numbers filled in and a gap for the reason.
- Download the breakdown as a CSV.

## How to run

Download the folder and open `index.html` in a browser. There is nothing to install. The page loads its font from Google Fonts. What you type stays in the browser tab and is gone when you close it.

## What I learned

- Units can be above budget while margin falls. In the sample, customers moved to the cheaper product.
- The draft should stop where the data stops. It knows what moved, not why.
