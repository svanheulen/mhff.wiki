```C
int flags_offset;
int magic;
int supply_box_offset;
int unknown[4];
int reward_box1_offset;
int reward_box2_offset;
int reward_box3_offset;
int boss_offset;
int unknown_offset;
int unknown_offset;
char boss_stats_1[8];
char boss_stats_2[8];
char boss_stats_3[8];
char boss_stats_4[8];
char boss_stats_5[8];
char monster_stats[8];
int unknown[4];
int guild_points;
int unknown[10];
int flags;
int fee;
int reward;
int penalty;
int unknown;
int time;
int unknown;
int text_offset;
short id;
short stars;
char locale;
char terms1;
char terms2;
char unknown;
int total_boss_count;
int unknown;
short boss1_id;
short boss1_count;
int unknown;
short boss2_id;
short boss2_count;
int unknown[3];
short boss_icons[5];
short unknown;
int unknown[3];
```

@ supply box offset
```C
char id;
char count;
short unknown;
int supply_items_offset;
```

@ suppy items offset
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
int subquest_offset;
```