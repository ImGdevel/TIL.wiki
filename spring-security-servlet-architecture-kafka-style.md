This document describes how Spring Security processes an HTTP request in a Servlet-based application.

The goal is to make the request path explicit: where the container filter chain ends, where Spring Security begins, how a `SecurityFilterChain` is selected, and where custom filters fit into that flow.

## Introduction

Spring Security is not a single filter that performs all security-related work.

Instead, it is a set of filters organized behind a proxy and applied through a request-specific filter chain. If that structure is not clear, it becomes difficult to explain why a request returns `401` or `403`, why a CORS preflight request fails before reaching the controller, or why a custom authentication filter runs at an unexpected point.

At a high level, the request path is as follows:

```text
Client Request
-> Servlet Container Filter Chain
-> DelegatingFilterProxy
-> FilterChainProxy
-> SecurityFilterChain
-> Security Filters
-> DispatcherServlet / Controller
```

<br />

---

## Request Processing Path

The request first enters the Servlet container filter chain. This is where general-purpose web filters such as encoding, logging, and CORS may already be present.

When the request reaches `DelegatingFilterProxy`, control is handed to Spring Security. The proxy itself does not authenticate or authorize the request. Its responsibility is to delegate to the Spring-managed bean named `springSecurityFilterChain`.

The actual entry point is `FilterChainProxy`. This component inspects the current request, selects the first matching `SecurityFilterChain`, and invokes the filters defined in that chain.

Once the selected filters complete, the request continues to `DispatcherServlet` and then to the controller. At the end of the request, Spring Security also clears the `SecurityContext`.

<br />

---

## Core Components

| Component | Responsibility |
| --- | --- |
| Servlet Container Filter Chain | Runs container-level filters before Spring Security takes over |
| DelegatingFilterProxy | Connects the Servlet filter world to the Spring bean world |
| FilterChainProxy | Selects the matching `SecurityFilterChain` and runs it |
| SecurityFilterChain | Defines which security filters apply to a request |
| Security Filters | Perform authentication, anonymous handling, exception translation, and authorization |

The distinction between these components matters because failures often happen before the request reaches application code.

For example:

- a CORS preflight request may fail in the surrounding filter chain
- an unauthenticated request may be rejected before controller execution
- a custom filter may run in the wrong place because it was attached relative to the wrong reference filter

<br />

---

## Selecting a SecurityFilterChain

Spring Security can define more than one `SecurityFilterChain`.

This is commonly used to separate API traffic from web traffic, or to apply different authentication mechanisms to different request patterns.

```java
@Bean
@Order(1)
SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}

@Bean
@Order(2)
SecurityFilterChain webChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}
```

In this example, requests under `/api/**` are processed by `apiChain`. Other requests fall through to `webChain`.

The important rule is that Spring Security uses the first matching chain. Because of that, chain order and matcher breadth matter as much as the filter definitions themselves.

<br />

---

## Filter Ordering

Within the selected chain, filters run in a defined order. That order affects behavior.

The exact set of filters depends on configuration, but the following filters are commonly involved:

- `SecurityContextHolderFilter`
- `UsernamePasswordAuthenticationFilter`
- `AnonymousAuthenticationFilter`
- `ExceptionTranslationFilter`
- `AuthorizationFilter`

When reading a security configuration, the key question is not only which filter is present, but when it runs.

For example, a filter that creates an `Authentication` object must run before authorization decisions are made. A filter that depends on the current authenticated principal usually belongs later in the chain, after the authentication state is available.

<br />

---

## Adding a Custom Filter

Custom filters are usually added relative to an existing filter.

```java
http.addFilterBefore(customFilter, UsernamePasswordAuthenticationFilter.class);
```

That style of configuration is only meaningful if the reference point is understood.

When deciding where to place a custom filter, the following questions are usually enough:

| Question | Implication |
| --- | --- |
| Does the filter create authentication? | It should run before authorization |
| Does the filter read the authenticated user? | It should run after authentication is established |
| Should Spring Security translate its failure into `401`, `403`, or redirect behavior? | Its position relative to `ExceptionTranslationFilter` matters |

If a custom filter is declared as a Spring bean, it is also important to avoid container-level duplicate registration.

```java
@Bean
FilterRegistrationBean<CustomFilter> customFilterRegistration(CustomFilter filter) {
    FilterRegistrationBean<CustomFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

Without this guard, the same filter may run once in the container chain and again in the Spring Security chain.

<br />

---

## Common Failure Cases

The following issues are usually easier to explain once the Servlet architecture is clear.

| Symptom | First place to inspect |
| --- | --- |
| A request fails with `401` or `403` before reaching the controller | Security filter chain and exception handling |
| CORS preflight fails unexpectedly | Container filters and security integration order |
| `/api/**` traffic uses the wrong rules | Chain order and matcher definitions |
| A custom filter runs too early or too late | Reference filter used in `addFilterBefore` or `addFilterAfter` |
| A filter runs twice | Duplicate container registration |

<br />

---

## Troubleshooting

The fastest way to debug this area is to inspect chain selection, filter order, and authentication state together.

Useful checks include:

- enable `logging.level.org.springframework.security=DEBUG`
- inspect the chains returned by `FilterChainProxy#getFilterChains()`
- log the current `SecurityContextHolder` state during request processing
- verify which matcher selected the active `SecurityFilterChain`

<br />

---

## Summary

Spring Security in a Servlet application is best understood as a request pipeline.

The container executes its own filters first, `DelegatingFilterProxy` passes control to Spring Security, `FilterChainProxy` selects the matching `SecurityFilterChain`, and the filters in that chain perform authentication and authorization before the request reaches application code.

Once that request path is clear, related topics such as authentication flow, exception translation, CORS handling, and custom filter placement become easier to reason about.
