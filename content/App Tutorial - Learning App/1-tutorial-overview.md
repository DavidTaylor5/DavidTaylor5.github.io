---
title: Tutorial Overview - Learn Android Dev
date: 12-13-2026
author: David Taylor
image: images/blog/article.png
summary: Explaining what this tutorial will be building
tags: tutorial overview
---

## Introduction

Hello my friend! If you are reading this, it means you probably want to learn or refine your skills in Android development. You are in good company, as I also appreciate the fine art of Android app development. 
I'm hoping that by creating this tutorial I can help others on their app development journey. 

The main goal of this tutorial is to show how an app can be created from scratch. Even in the era of AI development, it does make sense to know the fundamentals of writing android code. 

## What app is going to be made?
The tutorial itself will be an app which will help people learn the basics of Android development, whether for their own app making or for passing interviews. 
To serve this purpose, I will walk you through an android app which provides a user three different functionalities. 
1) User can read different topics about Android, making learning habitual. 
2) User can create notecards, I found that notecards are vital for memorizing concepts and being able to explain them during interviews. Repitition creates learning.
3) User can take Quizzes based on the notecards, given a quiz, user can write down the answer and if the keywords are answered it is correct. 

## Android App Development Overview

Android is the operating system used by a majority of people around the world for their mobile devices. Because of that, development of android apps is heavily tied to Google and their platform and their apis (application programming interfaces). 
Google provides the basic libraries and structure for Android development and their documentation is verify readable and helpful. https://developer.android.com/develop

The main programming language for Android apps is Kotlin, the legacy language for Android is Java. 
This tutorial will teach some advanced Kotlin code, but it's probably best to become proficient in Kotlin before starting this tutorial. 

The main IDE for writing that code is Android Studio.

```kotlin
NOTE: Android Studio tips and tricks is coming soon!
```

## Kotlin Example

```kotlin
fun helloWorld(name: String) {
    Timber.d("Hello $name!") // Timber is a recommended logging library for Android Dev!
}
```
