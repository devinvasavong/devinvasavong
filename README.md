Hi there :)
```rust
struct GitHub {
    name: String,
    pronouns: [String; 2],
    age: u32,
    location: String,
    major: String,
    graduation_date: String,
}

fn main() {
    let devin_vasavong = GitHub {
        name: String::from("Devin Vasavong"),
        pronouns: [String::from("He"), String::from("Him")],
        age: 21,
        location: String::from("Rochester, New York"),
        major: String::from("Software Engineering"),
        graduation_date: String::from("May 8, 2027")
    };
}
```
