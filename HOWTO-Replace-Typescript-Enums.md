Enums are deprecated for noble reasons. Here's how to replace them.

### Enums without values

Old way:

```ts
enum Role {
  Admin,
  User,
  Viewer
};
```

New way:

```ts
type Role = "Admin" | "User" | "Viewer"
```

New way, but you need runtime access:

```ts
const Role = ["Admin", "User", "Viewer"] as const;
type Role = typeof Role[number];
```

### Enums with values

Old way:

```ts
enum Role {
  Admin = "ADMIN",
  User = "USER",
  Viewer = "VIEWER"
};
```

New way:

```ts
const Role = {
  Admin: "ADMIN",
  User = "USER",
  Viewer = "VIEWER"
} as const;
type Role = typeof Role[keyof typeof Role];
```
