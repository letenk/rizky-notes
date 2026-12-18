---
title: "What Is a Closure and Why Is It Useful? (Go Examples)"
slug: "understanding-closures-in-go"
description: "A closure is a function that carries state from where it was created. What is a closure, why is it useful, and Go examples with a logger and HTTP middleware."
date: 2026-12-15T10:00:00+07:00
tags: ["go", "golang", "fundamental"]
cover:
  image: "/images/memahami-closure-pada-golang/cover.webp"
draft: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowToc: true
---

##### Photo by <a href="https://unsplash.com/@porkbellysteve?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Stephen Andrews</a> on <a href="https://unsplash.com/photos/a-green-sign-with-an-arrow-pointing-to-the-right-wDh2ukjB0lU?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Unsplash</a>

Sometimes we need a function that "remembers" something about itself: a configuration, a starting value, or state that differs per instance. The quickest way people usually reach for is a global variable.

The problem is, globals come with side effects: anyone can change them, they're hard to trace, and the moment you need two different configurations you end up adding a second global variable. That's where `closure` comes in.

## What exactly is a closure?

Closures exist in plenty of programming languages. I'm using Go for the examples in this article, but the idea applies just the same in JavaScript, Python, and elsewhere.

Formally, a closure is a function's ability to keep access to variables from the lexical scope where it was created. In other words, even after the enclosing function has returned, the function it produced can still read (and even modify) the variables around it.

With closures, we can build a function that **carries its own configuration or state** without reaching for globals.

Here's a simple analogy: think of a closure as a bag packed when the function is created. The bag holds the variables around it. Wherever that function is called, the bag travels with it, and each function gets its own bag.

## Closures in Go: anonymous functions

In Go, closures are usually built with an anonymous function, i.e. a *function literal* without a name. That anonymous function can access variables from the lexical scope where it's declared.

In the example below, we want to create functions that have different configurations at initialization time. The idea is that the function returns information based on the variables we set up.

```go
package main

import "fmt"

func NewLogger(prefix string) func(string) {
    return func(message string) {
        fmt.Println(prefix, message)
    }
}

func main() {

    infoLogger := NewLogger("[INFO]")
    errorLogger := NewLogger("[ERROR]")

    infoLogger("Server started")
    errorLogger("Database connection failed")

}
```

When you run it, the output looks like this:

```bash
go run main.go
[INFO] Server started
[ERROR] Database connection failed
```

Why does calling `NewLogger` twice give it two different `prefix` values? And why, after initializing once with `[INFO]` and again with `[ERROR]`, does `infoLogger` still print `[INFO]`?

The answer is **state**. Every call to `NewLogger` creates a new environment with its own `prefix` variable. The returned function keeps a reference to that environment, so `infoLogger` and `errorLogger` don't step on each other even though the same function produced both.

So with closures, one function can produce several other functions, each with its own configuration or state. Those functions can then be called over and over without losing access to the configuration or state they carry.

## Used in middleware and HTTP handlers

You've probably seen something like this before:

```go
func AuthMiddleware(secret string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Simple token validation for demonstration
            token := r.Header.Get("Authorization")
            if token == "" || token != secret {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }

            // If the token matches, let the request through
            next.ServeHTTP(w, r)
        })
    }
}
```

Yep, that's a middleware with a simple token check. But the point isn't the validation. It's the shape: `AuthMiddleware()` returns a function that takes an `http.Handler` and returns an `http.Handler`, and inside that we build an anonymous function to validate the token the user sends.

This is where the role of the closure becomes obvious: the `secret` passed into `AuthMiddleware()` is still accessible to the handler that runs much later, when a request actually comes in.

Here's roughly how you'd use it (a snippet, not a complete file):

```go
func main() {

    auth := AuthMiddleware("my-secret")

    mux := http.NewServeMux()
    mux.Handle("/me", auth(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Hello, authenticated user!"))
    })))

    http.ListenAndServe(":8080", mux)
}
```

Notice `auth := AuthMiddleware("my-secret")`. Once the secret is initialized, every request to `/me` is validated against it, without us having to pass the secret as an extra parameter into the handler.

> The example is deliberately simplified. In a real application, tokens usually come as `Bearer <token>` and the validation is more involved (checking the signature, expiry, and so on).

## Wrapping up

Closures are very helpful when we want a function that keeps access to variables from the environment where it was created.

In the middleware above, for instance, the `secret` configuration can be set up in `main.go` and then used by a handler whose implementation lives in a separate file like `routes.go`. We don't need to pass `secret` around as a parameter because the closure already holds on to it.

Make sense? If you've been leaning on global variables for this kind of thing, a closure is the cleaner alternative: the state stays hidden, the scope is clear, and each instance can have its own configuration.

What I've written here is my personal learning notes. The explanations might be off in places, so if you have anything to add or correct, let's talk in the comments. The more we sharpen this together, the better.
Hope this helps 👋
