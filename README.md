# RIC Messages

Custom ROS2 Messages Library for the HelloRIC project.

## Project Structure

There are several interface types one can declare:

- Messages (in `/ric_messages/msg`)
- Services (in `/ric_messages/srv`)

## Adding your own interfaces

First, add a file in the corresponding folder for the type you desire. (`msg` for messages, `srv` for services). It should have the name `<Interface name here>.msg`, if it's a message and `<Interface name here>.srv`, if it's a service.

### The default interface types

The following table should provide a general idea of what base types ROS2 provides, but you can also use your custom types for the next sections.

| Type | Description |
|------|-------------|
| bool | A boolean value (True or False) |
| byte | A byte (8 bit number) |
| char | A character (16 bit number, unsigned) |
| float32 | A single-precision float |
| float64 | A double-precision float |
| int8 | An 8 bit integer, signed |
| uint8 | An 8 bit integer, unsigned |
| int16 | A 16 bit integer, signed |
| uint16 | A 16 bit integer, unsigned |
| int32 | A 32 bit integer, signed |
| uint32 | A 32 bit integer, unsigned |
| int64 | A 64 bit integer, signed |
| uint64 | A 64 bit integer, unsigned |
| string | A sequence of characters |
| wstring | A differently encoded type of string. |

Moreover, you can add an `[]` to demand an array of said type.

You can read more about it [on the official ROS2 Documentation about ROS2 Interfaces](https://docs.ros.org/en/humble/Concepts/Basic/About-Interfaces.html)

### Adding your own messages

If you want to add a message (`msg`), see this section. Otherwise, you can skip this part.

Messages have this format:

```
Type field_name
```

Where `Type` is the type and `field_name` the name that corresponds to the value of said type. `Type` can be one of the default types, but can also be one of the custom types you declared.

Example:

Suppose we want to add some greeter type. We want a list of people we can greet and we want a custom greet message such that we can use different language or styles of greeting (Welcome, Hello, Guten Tag, Hallo, ...)


`msg/Greet.msg`:

```
string greet_message
string[] people
```

To register your message type, add it to the `CMakeLists.txt`. You'll see a point `rosidl_generate_interfaces`, where you can just append the path to your message. For our example, it would look like this:

`CMakeLists.txt`:

```make
rosidl_generate_interfaces(${PROJECT_NAME}
  # Messages and Services go here
  # ...
  "msg/Greet.msg"
)
```

### Adding your own services

If you want to add a service (`srv`), see this section.

Services have this format:

```
Type request_param1
Type request_param2
---
Type return_value1
Type return_value2
```

You first declare your request parameters, then you add your return types below the dashed line. All of which are named.

Example:

Suppose we want to perform the most difficult task of them all: Add together two numbers.

`srv/Plus.srv`

```
int64 a
int64 b
---
int64 c
```

Now, we could create a service that takes two numbers `a` and `b` and adds them together and returns `c`.

To register your service type, add it to the `CMakeLists.txt`. You'll see a point `rosidl_generate_interfaces`, where you can just append the path to your service. For our example, it would look like this:

`CMakeLists.txt`:

```make
rosidl_generate_interfaces(${PROJECT_NAME}
  # Messages and Services go here
  # ...
  "srv/Plus.srv"
)
```
