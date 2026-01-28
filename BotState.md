# Bot State

```mermaid
classDiagram

    class bot_goal_t {

    }

    class bot_waypoint_t {
        +bot_goal_t goal
        +bot_waypoint_t* next, prev
    }

    bot_goal_t --* bot_waypoint_t
    bot_waypoint_t o-- bot_waypoint_t : list

    class bot_state_t {

    }

    bot_state_t o-- bot_waypoint_t

```

