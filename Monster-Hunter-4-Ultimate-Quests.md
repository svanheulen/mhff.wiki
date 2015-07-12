```C
int flags_offset;
int magic;
int supply_box_offset;
int unknown; // something to do with sub quests
int unknown[3];
int reward_box1_offset;
int reward_box2_offset;
int reward_box3_offset;
int boss_offset;
int monster_offset;
int intruder_offset;
char boss_stats_1[8];
char boss_stats_2[8];
char boss_stats_3[8];
char boss_stats_4[8];
char boss_stats_5[8];
char monster_stats[8];
int unknown[4];
int hr_points;
int hr_points_penalty;
int sub_hr_points;
int unknown[2];
int rank_related;
int unknown[5];
short flag1;
short flag2;
int fee;
int reward;
int penalty;
int sub_reward;
int time;
int intruder_probability;
int text_offset;
short id;
short stars;
char locale;
char terms1;
char terms2;
char unknown;
int main_quest_count;
int main_quest1_type;
short main_quest1_id;
short main_quest1_count;
int main_quest2_type;
short main_quest2_id;
short main_quest2_count;
int sub_quest_type;
short sub_quest_id;
short sub_quest_count;
int challenge_quest_offset;
short boss_icons[5];
short unknown;
```

@ supply box offset
```C
char id;
char count;
short unknown;
int supply_items_offset;
int delivery_condition;
int delivery_offset;
```

@ supply items offset
```C
short item_id;
short count;
```

@ reward box offset
```C
char unknown;
char unknown;
short unknown;
int reward_items_offset;
```

@ reward items offset
```C
short chance;
short item_id;
short count;
```

@ boss offset
```C
int boss_group_offset;
```

@ boss group offset
```C
int boss_type;
int spawn_quantity;
char spawn_condition;
char spawn_area;
char unknown;
char size_related1;
char size_related2;
char unknown[2];
char frenzy;
float coordinates[3];
int unknown[3];
```

@ monster offset
```C
int areas_offset;
...
```

@ intruder offset
```C
int probability;
int boss_type;
int spawn_quantity;
char unknown;
int spawn_area;
int unknown[6];
```

@ boss / monster stats
```C
short size_percentage;
char size_variation;
char health;
char attack;
char defense;
char stamina;
char unknown;
```

@ areas offset
```C
int monster_group_offset;
...
```

@ monster group offset
```C
int monster_type;
int monster_quantity;
char spawn_condition;
char spawn_area;
char unknown[6];
float unknown[3];
int unknown[3];
```

@ challenge quest offset
```C
int unknown[7];
char weapon[28];
char chest[28];
char waist[28];
char arms[28];
char legs[28];
char head[28];
char talisman[28];
int unknown;
short item_id;
short count;
...
```

@ text offset
```C
int language1_offset;
int language2_offset;
int language3_offset;
int language4_offset;
int language5_offset;
```

@ language offset
```C
int title_offset;
int success_offset;
int failure_offset;
int summary_offset;
int main_monsters_offset;
int client_offset;
int sub_quest_offset;
```

@ title offset
```C
short[32] title; // Each short represents a Unicode character
```