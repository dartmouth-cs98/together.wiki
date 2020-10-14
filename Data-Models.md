# Data Models
```
game_manager: {
    int task_progress,
    int disease_progress,
    double infection_chance,    
    int difficulty_setting
}

Player: {
    string username,
    string color,
    string hat,
    int infection_level,
    string role,
    int food,
    int water,
    list inventory,
    hashtable tasks,
    int x,                // native
    int y,                // native
    int image_angle,      // native, direction
    int movement_speed,
    double time_since_hands_washed,
    bool mask_on
}


NPC: {
    bool infected,
    behavior,
}


Task object: {
    bool completed,
    bool contaminated,
    
}

Buildings: {
    type,
    location,
    inside,                // Where the door leads
}

Tiles: {
    type,                 //Road, grass, wall etc
    location,
}

Cars: {
    location,
    bool driving,
    
}


```