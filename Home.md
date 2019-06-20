Welcome to the GuildLeader wiki!

  
  
  
  
a raid consists of 1+ bosses  
a boss consists of 1+ phases, hitpoints, 0+ ticks (countdown timer)  
a phase consists of:  
    * dps to tank  
    * dps to party  
    * 0+ secondary effects  
    * 0+ hitpoints  
    * 0+ ticks (countdown timer)  
a secondary effect consists of:  
    * 0+ dps to tank  
    * 0+ dps to party  
    * 0+ hitpoints OR 1+ shutoff trigger  
    * 0+ ticks (countdown timer)  
  
  
  
Raid loop consists of 1+ ticks  
for each tick:  
    * apply phase dps to tank (if boss.ticks<=0, x10)  
    * apply phase dps to party (if boss.ticks<=0, x10)  
    * apply 2ef dps to tank  
    * apply 2ef dps to party  
    * apply party healing to tank  
    * apply party healing to party  
    * check tank hitpoints  
    * check party hitpoints  
    * if 2ef && 2ef.shutofftrigger, remaining party apply shutoff trigger to 2ef  
    * if 2ef.hitpoints>0, remaining party apply dps to 2ef  
    * if phase.hitpoints>0, remaining party apply dps to phase  
    * else remaining party apply dps to boss  
    * check for 2ef countdown  
    * check for phase change  
  
