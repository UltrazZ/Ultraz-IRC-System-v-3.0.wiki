#if defined U_L_T_R_A_Z_I_R_C
   ==========================================   Ultraz IRC System  =======================================================
								             :: Scripted By Ultraz  ::
								                :: Helpers ::
								       :: Incognito for The IRC Plugin ::
								         :: Y_Less for sscanf Plugin. ::
								           :: Thanks to SA:MP Forum ::
								                 :: Advise ::
								       :: Use irc.tl in Servers channels ::
   =========================================================================================================================
                                             : I am Learning Scripts :
                                                   : Mapper :
                                          Skype : facebook:zeyad.alsayed14 :
                                                  : IRC Scripter :
                                           : Need any help just tell me :
					                          : Ultraz IRC System :

   =================================================== Enjoy the Commands ==================================================
#endif

                            // ======================= [ INCLUDES ] ===================== //
#include <a_samp>
#include <YSI\y_ini>
#include <zcmd>

#include <irc>

#include <sscanf2>
                          // ====================== [ DEFINES ] =====================//


#define BOT_1_MAIN_NICKNAME "YourFirstBotName"
#define BOT_1_ALTERNATE_NICKNAME "BotNickname"
#define BOT_1_REALNAME "Bot1Realname"
#define BOT_1_USERNAME "Bot1Username"

#define BOT_2_MAIN_NICKNAME "YourSecondBotName"
#define BOT_2_ALTERNATE_NICKNAME "BotNickname"
#define BOT_2_REALNAME "Bot2Realname"
#define BOT_2_USERNAME "Bot1Username"


//Define Here as You want ( the irc network ) ( the channel )
#define IRC_SERVER "irc.tl"
#define IRC_PORT (6667)
#define IRC_CHANNEL "#yourchannel"
#define MAX_BOTS (2)

#define MAX_WARNINGS 3

#define PLUGIN_VERSION "1.4.8" // the irc plugin version
#define RED         0xff0000FF
#define GREEN       0x00ff33FF
#define LIME 		0x14FF18

new botIDs[MAX_BOTS], groupID;
new HydraEnabled[MAX_PLAYERS];
new MegaJump[MAX_PLAYERS];
/*
 When the filterscript load , the bots will connect automaticly to the channel you typed in Line number 23 " define #yourchannel "
*/
public OnPlayerStateChange(playerid, newstate, oldstate)
{
    if(MegaJump[playerid] == 1)
    {
        if(newstate == KEY_JUMP)
        {
            new Float:P[3];
            GetPlayerPos(playerid,P[0],P[1],P[2]);
            GetPlayerVelocity(playerid,P[0],P[1],P[2]);
            SetPlayerVelocity(playerid,P[0],P[1],P[2]+5.0);
        }
    }
    if(newstate == PLAYER_STATE_DRIVER)
    {
        if(HydraEnabled[playerid] == 0)
        {
            new vehicleid = GetPlayerVehicleID(playerid);
            if(GetVehicleModel(vehicleid) == 520)
            {
                RemovePlayerFromVehicle(playerid);
                SendClientMessage(playerid, RED, "The Hydra has been Disabled By Adminitstrator (IRC)");
            }
        }
    }
	return 1;
}

public OnFilterScriptInit()
{
	// Connect First Bot
	botIDs[0] = IRC_Connect(IRC_SERVER, IRC_PORT, BOT_1_MAIN_NICKNAME, BOT_1_REALNAME, BOT_1_USERNAME);
	IRC_SetIntData(botIDs[0], E_IRC_CONNECT_DELAY, 20);
	//Connect Second Bot
	botIDs[1] = IRC_Connect(IRC_SERVER, IRC_PORT, BOT_2_MAIN_NICKNAME, BOT_2_REALNAME, BOT_2_USERNAME);
	IRC_SetIntData(botIDs[1], E_IRC_CONNECT_DELAY, 30);
	groupID = IRC_CreateGroup();
	return 1;
}

/*
	When the filterscript is unloaded, the bots will disconnect, and the group
	will be destroyed.
*/

public OnFilterScriptExit()
{
	// Disconnect the first bot
	IRC_Quit(botIDs[0], "Filterscript exiting");
	// Disconnect the second bot
	IRC_Quit(botIDs[1], "Filterscript exiting");
	// Destroy the group
	IRC_DestroyGroup(groupID);
	return 1;
}



public OnPlayerConnect(playerid)
{
	new joinMsg[128], name[MAX_PLAYER_NAME];
	GetPlayerName(playerid, name, sizeof(name));
	format(joinMsg, sizeof(joinMsg), "02[%d] 03-Server- %s has Connected to the server.", playerid, name);
	IRC_GroupSay(groupID, IRC_CHANNEL, joinMsg);
	return 1;
}

public OnPlayerDisconnect(playerid, reason)
{
	new leaveMsg[128], name[MAX_PLAYER_NAME], reasonMsg[8];
	switch(reason)
	{
		case 0: reasonMsg = "Timeout";
		case 1: reasonMsg = "Leaving";
		case 2: reasonMsg = "Kicked";
	}
	GetPlayerName(playerid, name, sizeof(name));
	format(leaveMsg, sizeof(leaveMsg), "02[%d] 03-Server- %s has Left the server. (%s)", playerid, name, reasonMsg);
	IRC_GroupSay(groupID, IRC_CHANNEL, leaveMsg);
	return 1;
}

public OnPlayerDeath(playerid, killerid, reason)
{
	new msg[128], killerName[MAX_PLAYER_NAME], reasonMsg[32], playerName[MAX_PLAYER_NAME];
	GetPlayerName(killerid, killerName, sizeof(killerName));
	GetPlayerName(playerid, playerName, sizeof(playerName));
	if (killerid != INVALID_PLAYER_ID)
	{
		switch (reason)
		{
			case 0: reasonMsg = "Unarmed";
			case 1: reasonMsg = "Brass Knuckles";
			case 2: reasonMsg = "Golf Club";
			case 3: reasonMsg = "Night Stick";
			case 4: reasonMsg = "Knife";
			case 5: reasonMsg = "Baseball Bat";
			case 6: reasonMsg = "Shovel";
			case 7: reasonMsg = "Pool Cue";
			case 8: reasonMsg = "Katana";
			case 9: reasonMsg = "Chainsaw";
			case 10: reasonMsg = "Dildo";
			case 11: reasonMsg = "Dildo";
			case 12: reasonMsg = "Vibrator";
			case 13: reasonMsg = "Vibrator";
			case 14: reasonMsg = "Flowers";
			case 15: reasonMsg = "Cane";
			case 22: reasonMsg = "Pistol";
			case 23: reasonMsg = "Silenced Pistol";
			case 24: reasonMsg = "Desert Eagle";
			case 25: reasonMsg = "Shotgun";
			case 26: reasonMsg = "Sawn-off Shotgun";
			case 27: reasonMsg = "Combat Shotgun";
			case 28: reasonMsg = "MAC-10";
			case 29: reasonMsg = "MP5";
			case 30: reasonMsg = "AK-47";
			case 31: reasonMsg = "M4";
			case 32: reasonMsg = "TEC-9";
			case 33: reasonMsg = "Country Rifle";
			case 34: reasonMsg = "Sniper Rifle";
			case 37: reasonMsg = "Fire";
			case 38: reasonMsg = "Minigun";
			case 41: reasonMsg = "Spray Can";
			case 42: reasonMsg = "Fire Extinguisher";
			case 49: reasonMsg = "Vehicle Collision";
			case 50: reasonMsg = "Vehicle Collision";
			case 51: reasonMsg = "Explosion";
			default: reasonMsg = "Unknown";
		}
		format(msg, sizeof(msg), "04-Kill- %s killed %s. (%s)", killerName, playerName, reasonMsg);
	}
	else
	{
		switch (reason)
		{
			case 53: format(msg, sizeof(msg), "04*** %s died. (Drowned)", playerName);
			case 54: format(msg, sizeof(msg), "04*** %s died. (Collision)", playerName);
			default: format(msg, sizeof(msg), "04*** %s died.", playerName);
		}
	}
	IRC_GroupSay(groupID, IRC_CHANNEL, msg);
	return 1;
}

public OnPlayerText(playerid, text[])
{
	new name[MAX_PLAYER_NAME], ircMsg[256];
	GetPlayerName(playerid, name, sizeof(name));
	format(ircMsg, sizeof(ircMsg), "02[%d] 07%s: %s", playerid, name, text);
	IRC_GroupSay(groupID, IRC_CHANNEL, ircMsg);
	return 1;
}


public IRC_OnConnect(botid, ip[], port)
{
	printf("*** IRC_OnConnect: Bot ID %d connected to %s:%d", botid, ip, port);
	// Join the channel
	IRC_JoinChannel(botid, IRC_CHANNEL);
	// Add the bot to the group
	IRC_AddToGroup(groupID, botid);
	return 1;
}

/*
	This callback is executed whenever a current connection is closed. The
	plugin may automatically attempt to reconnect per user settings. IRC_Quit
	may be called at any time to stop the reconnection process.
*/

public IRC_OnDisconnect(botid, ip[], port, reason[])
{
	printf("*** IRC_OnDisconnect: Bot ID %d disconnected from %s:%d (%s)", botid, ip, port, reason);
	// Remove the bot from the group
	IRC_RemoveFromGroup(groupID, botid);
	return 1;
}

/*
	This callback is executed whenever a connection attempt begins. IRC_Quit may
	be called at any time to stop the reconnection process.
*/

public IRC_OnConnectAttempt(botid, ip[], port)
{
	printf("*** IRC_OnConnectAttempt: Bot ID %d attempting to connect to %s:%d...", botid, ip, port);
	return 1;
}

/*
	This callback is executed whenever a connection attempt fails. IRC_Quit may
	be called at any time to stop the reconnection process.
*/

public IRC_OnConnectAttemptFail(botid, ip[], port, reason[])
{
	printf("*** IRC_OnConnectAttemptFail: Bot ID %d failed to connect to %s:%d (%s)", botid, ip, port, reason);
	return 1;
}

/*
	This callback is executed whenever a bot joins a channel.
*/

public IRC_OnJoinChannel(botid, channel[])
{
	printf("*** IRC_OnJoinChannel: Bot ID %d joined channel %s", botid, channel);
	return 1;
}

/*
	This callback is executed whenevever a bot leaves a channel.
*/

public IRC_OnLeaveChannel(botid, channel[], message[])
{
	printf("*** IRC_OnLeaveChannel: Bot ID %d left channel %s (%s)", botid, channel, message);
	return 1;
}

/*
	This callback is executed whenevever a bot is invited to a channel.
*/
/*
	This callback is executed whenevever a bot is kicked from a channel. If the
	bot cannot immediately rejoin the channel (in the event, for example, that
	the bot is kicked and then banned), you might want to set up a timer here
	for rejoin attempts.
*/

public IRC_OnKickedFromChannel(botid, channel[], oppeduser[], oppedhost[], message[])
{
	printf("*** IRC_OnKickedFromChannel: Bot ID %d kicked by %s (%s) from channel %s (%s)", botid, oppeduser, oppedhost, channel, message);
	IRC_JoinChannel(botid, channel);
	return 1;
}

public IRC_OnUserDisconnect(botid, user[], host[], message[])
{
	printf("*** IRC_OnUserDisconnect (Bot ID %d): User %s (%s) disconnected (%s)", botid, user, host, message);
	return 1;
}

public IRC_OnUserJoinChannel(botid, channel[], user[], host[])
{
	printf("*** IRC_OnUserJoinChannel (Bot ID %d): User %s (%s) joined channel %s", botid, user, host, channel);
	return 1;
}

public IRC_OnUserLeaveChannel(botid, channel[], user[], host[], message[])
{
	printf("*** IRC_OnUserLeaveChannel (Bot ID %d): User %s (%s) left channel %s (%s)", botid, user, host, channel, message);
	return 1;
}

public IRC_OnUserKickedFromChannel(botid, channel[], kickeduser[], oppeduser[], oppedhost[], message[])
{
	printf("*** IRC_OnUserKickedFromChannel (Bot ID %d): User %s kicked by %s (%s) from channel %s (%s)", botid, kickeduser, oppeduser, oppedhost, channel, message);
}

public IRC_OnUserNickChange(botid, oldnick[], newnick[], host[])
{
	printf("*** IRC_OnUserNickChange (Bot ID %d): User %s (%s) changed his/her nick to %s", botid, oldnick, host, newnick);
	return 1;
}

public IRC_OnUserSetChannelMode(botid, channel[], user[], host[], mode[])
{
	printf("*** IRC_OnUserSetChannelMode (Bot ID %d): User %s (%s) on %s set mode: %s", botid, user, host, channel, mode);
	return 1;
}

public IRC_OnUserSetChannelTopic(botid, channel[], user[], host[], topic[])
{
	printf("*** IRC_OnUserSetChannelTopic (Bot ID %d): User %s (%s) on %s set topic: %s", botid, user, host, channel, topic);
	return 1;
}

public IRC_OnUserSay(botid, recipient[], user[], host[], message[])
{
	printf("*** IRC_OnUserSay (Bot ID %d): User %s (%s) sent message to %s: %s", botid, user, host, recipient, message);
	// Someone sent the bot a private message
	if (!strcmp(recipient, BOT_1_MAIN_NICKNAME) || !strcmp(recipient, BOT_2_MAIN_NICKNAME))
	{
		IRC_Say(botid, user, "You sent me a PM!");
	}
	return 1;
}

public IRC_OnUserNotice(botid, recipient[], user[], host[], message[])
{
	printf("*** IRC_OnUserNotice (Bot ID %d): User %s (%s) sent notice to %s: %s", botid, user, host, recipient, message);
	// Someone sent the bot a notice (probably a network service)
	if (!strcmp(recipient, BOT_1_MAIN_NICKNAME) || !strcmp(recipient, BOT_2_MAIN_NICKNAME))
	{
		IRC_Notice(botid, user, "You sent me a notice!");
	}
	return 1;
}

public IRC_OnUserRequestCTCP(botid, user[], host[], message[])
{
	printf("*** IRC_OnUserRequestCTCP (Bot ID %d): User %s (%s) sent CTCP request: %s", botid, user, host, message);
	// Someone sent a CTCP VERSION request
	if (!strcmp(message, "VERSION"))
	{
		IRC_ReplyCTCP(botid, user, "VERSION SA-MP IRC Plugin v" #PLUGIN_VERSION "");
	}
	return 1;
}

public IRC_OnUserReplyCTCP(botid, user[], host[], message[])
{
	printf("*** IRC_OnUserReplyCTCP (Bot ID %d): User %s (%s) sent CTCP reply: %s", botid, user, host, message);
	return 1;
}

public IRC_OnReceiveNumeric(botid, numeric, message[])
{
	// Check if the numeric is an error defined by RFC 1459/2812
	if (numeric >= 400 && numeric <= 599)
	{
		const ERR_NICKNAMEINUSE = 433;
		if (numeric == ERR_NICKNAMEINUSE)
		{
			// Check if the nickname is already in use
			if (botid == botIDs[0])
			{
				IRC_ChangeNick(botid, BOT_1_ALTERNATE_NICKNAME);
			}
			else if (botid == botIDs[1])
			{
				IRC_ChangeNick(botid, BOT_2_ALTERNATE_NICKNAME);
			}
		}
		printf("*** IRC_OnReceiveNumeric (Bot ID %d): %d (%s)", botid, numeric, message);
	}
	return 1;
}

/*
	This callback is useful for logging, debugging, or catching error messages
	sent by the IRC server.
*/

public IRC_OnReceiveRaw(botid, message[])
{
	new File:file;
	if (!fexist("irc_log.txt"))
	{
		file = fopen("irc_log.txt", io_write);
	}
	else
	{
		file = fopen("irc_log.txt", io_append);
	}
	if (file)
	{
		fwrite(file, message);
		fwrite(file, "\r\n");
		fclose(file);
	}
	return 1;
}

/*
	Some examples of channel commands are here. You can add more very easily;
	their implementation is identical to that of ZeeX's zcmd.
*/
CMD:irc(playerid,params[])
{
    new string[256];
    new PlayerName3[MAX_PLAYER_NAME];
    GetPlayerName(playerid, PlayerName3, sizeof(PlayerName3));
    if(isnull(params)) return SendClientMessage(playerid,GREEN, "USAGE: /irc [Message] ");
    format(string, sizeof(string), "7,1PM from %s(%d) to IRC: %s",PlayerName3,playerid,params);
    IRC_GroupSay(groupID, IRC_CHANNEL,string);
    format(string, sizeof(string), "[IRC PM] %s(%d): %s",PlayerName3,playerid,params);
    return 1;
}

IRCCMD:msg(botid, channel[], user[], host[], params[])
{
 	if (IRC_IsHalfop(botid, channel, user)) // back
	{
	    if (!isnull(params))
		{
			new msg[128];
			// Echo the formatted message
			format(msg, sizeof(msg), "02*** Admin %s [IRC]: %s", user, params);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "*** Admin %s [IRC]: %s", user, params);
			SendClientMessageToAll(0x14FF18, msg);
		}
	}
	else if (IRC_IsVoice(botid, channel, user))
	{
		// Check if the user entered any text
		if (!isnull(params))
		{
			new msg[128];
			// Echo the formatted message
			format(msg, sizeof(msg), "02Guest %s [IRC]: %s", user, params);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "Guest %s [IRC]: %s", user, params);
			SendClientMessageToAll(0x14FF18, msg);
		}
	}
	return 1;
}

IRCCMD:say(botid, channel[], user[], host[], params[])
{
 	if (IRC_IsHalfop(botid, channel, user)) // back
	{
	    if (!isnull(params))
		{
			new msg[128];
			// Echo the formatted message
			format(msg, sizeof(msg), "02*** Admin %s [IRC]: %s", user, params);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "*** Admin %s [IRC]: %s", user, params);
			SendClientMessageToAll(0x14FF18, msg);
		}
	}
	 else if (IRC_IsVoice(botid, channel, user))
	{
		// Check if the user entered any text
		if (!isnull(params))
		{
			new msg[128];
			// Echo the formatted message
			format(msg, sizeof(msg), "02Guest %s [IRC]: %s", user, params);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "Guest %s [IRC]: %s", user, params);
			SendClientMessageToAll(0x14FF18, msg);
		}
	}
	return 1;
}

IRCCMD:kick(botid, channel[], user[], host[], params[])
{
	// Check if the user is at least a halfop in the channel
	if (IRC_IsHalfop(botid, channel, user))
	{
		new playerid, reason[64];
		// Check if the user at least entered a player ID
		if (sscanf(params, "dS(No reason)[64]", playerid, reason))
		{
			return 1;
		}
		// Check if the player is connected
		if (IsPlayerConnected(playerid))
		{
			// Echo the formatted message
			new msg[128], name[MAX_PLAYER_NAME];
			GetPlayerName(playerid, name, sizeof(name));
			format(msg, sizeof(msg), "02-Server- %s has been Kicked by %s on IRC. (%s)", name, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been Kicked by %s on IRC. (%s)", name, user, reason);
			SendClientMessageToAll(0xD2691EAA, msg);
			// Kick the player
			Kick(playerid);
		}
	}
	return 1;
}

IRCCMD:ban(botid, channel[], user[], host[], params[])
{
	// Check if the user is at least an op in the channel
	if (IRC_IsOp(botid, channel, user))
	{
		new playerid, reason[64];
		// Check if the user at least entered a player ID
		if (sscanf(params, "dS(No reason)[64]", playerid, reason))
		{
			return 1;
		}
		// Check if the player is connected
		if (IsPlayerConnected(playerid))
		{
			// Echo the formatted message
			new msg[128], name[MAX_PLAYER_NAME];
			GetPlayerName(playerid, name, sizeof(name));
			format(msg, sizeof(msg), "05-Server- %s has been Banned by Admin %s (IRC). (%s)", name, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s Has been Banned by Admin %s (IRC). | Reason: %s", name, user, reason);
			SendClientMessageToAll(0xD2691EAA, msg);
			// Ban the player
			BanEx(playerid, reason);
		}
	}
	return 1;
}

IRCCMD:rcon(botid, channel[], user[], host[], params[])
{
	// Check if the user is at least an op in the channel
	if (IRC_IsOwner(botid, channel, user))
	{
		// Check if the user entered any text
		if (!isnull(params))
		{
			// Check if the user did not enter any invalid commands
			if (strcmp(params, "exit", true) != 0 && strfind(params, "loadfs irc", true) == -1)
			{
				// Echo the formatted message
				new msg[128];
				format(msg, sizeof(msg), "RCON command %s has been executed.", params);
				IRC_GroupSay(groupID, channel, msg);
				// Send the command
				SendRconCommand(params);
			}
		}
	}
	return 1;
}
IRCCMD:cmds(botid, channel[], user[], host[], params[])
{
  IRC_GroupSay(groupID,IRC_CHANNEL,"-Server- Player IRC Commands");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!say or !msg to speak to ingame , !pm id text , !getid name < to get id one by name > \n!getname id <to get the name of the id you typed>\n!credits to see IRC Credits");
  return 1;
}
IRCCMD:acmds(botid, channel[], user[], host[], params[])
{
  IRC_GroupSay(groupID,IRC_CHANNEL,"*-Server- Admin IRC Commands");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*=====================================================>>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!Admin << to speak as an admin >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!Flip id<< to Flip Player car using id - !flip id - >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!weapscheck id<< to check player weapons by id >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!repair id<< to repair player vehicle by id >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!getinfo id<< to get player info as ip,health,armour,etc. >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!ann or !announce << to announce words from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!givenrg , !givehydra , !giveinfernus , !giveturismo , !givemonster to give someone cars from irc\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!deagletime , !rockettime , !miniguntime , !sawntime to give some one weapon from irc\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!disarm id<< to disarm someone from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!disablestuntbonus / !enablestuntbonus to enable/disablestuntbonus<< to enable/disable stunts bonus >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!slap id << to slap player from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!warn << to warn player from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!clearchat << to clear chat from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!freeze / !unfreeze << to freeze and unfreeze from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!respawncars << to respawncars from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!unban << to unban someone from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!unbanip << to unban ip of someone from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!ban << to ban someone from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!kick << to kick someone from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!resetcash << to reset someone cash from irc >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!fu << to fuck someone from irc : Drunk/colour/skin : changing >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!explode << to explode someone from irc>> !sexplode to explode someone silently\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!healall << to healall players in game>>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!armourall << to armour all players in game>>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!disablegodmode << to disablegodmode for someone on irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!heal << to heal someone on irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!armour << to armour someone on irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!akill << to kill someone on irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!skill << to silently kill someone on irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!force << to force someone on irc to class selection> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!getip << to get ip someone from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!hug << to hug someone from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!lick << to lick someone from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!poke << to poke someone from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!resetstats << to reset someone stats from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!highon << to enable highjump for someone from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*!highoff << to disable highjump for someone from irc> >>\n");
  IRC_GroupSay(groupID,IRC_CHANNEL,"*===============================================================\n");
}
IRCCMD:forum(botid, channel[], user[], host[], params[])
{
        new string29[128];
        new string30[128];

        if (IRC_IsVoice(botid, channel, user))
        {
                format(string29, 128, "Register Today at our Forums - http://yourforum.com and Visit our Website yourwebsite.cf");
                format(string30, 128, "Register Today at our Forums - http://yourwebsite and Visit our Website yourwebsite.cf");

                IRC_GroupSay(groupID, channel, string29);

                SendClientMessageToAll(0x00E800C8, string30);
        }
        return 1;
}
IRCCMD:getname(botid, channel[], user[], host[], params[])
{
        new playerid;
        //Playerid
        if (sscanf(params, "d", playerid))
        {
                return 1;
        }
        if(IsPlayerConnected(playerid))
        {
                new msg[128], name[MAX_PLAYER_NAME];
                GetPlayerName(playerid, name, sizeof(name));
                format(msg, sizeof(msg), "-Server- Online player's name %s", name, user);
                IRC_GroupSay(groupID, channel, msg);
        }
        return 1;
}
IRCCMD:getinfo(botid, channel[], user[], host[], params[])
{
        new playerid, pIP[128], Float:health, Float:armour;

        if (sscanf(params, "d", playerid))
        {
                return 1;
        }
        if(IsPlayerConnected(playerid))
        {
                new msg[128], name[MAX_PLAYER_NAME];
                GetPlayerName(playerid, name, sizeof(name));
                GetPlayerIp(playerid, pIP, 128);
                GetPlayerHealth(playerid, health);
                GetPlayerArmour(playerid, armour);
                new ping;
                ping = GetPlayerPing(playerid);
                format(msg, sizeof(msg), "-Server- [ADMIN SPEC] %s's info: PLAYER-IP: %s | PLAYER-Health: %d | PLAYER-Armour: %d | PLAYER-Ping: %d  ", name, pIP, floatround(health), floatround(armour), ping);
                IRC_GroupSay(groupID, channel, msg);
        }
        return 1;
}
IRCCMD:crash(botid, channel[], user[], host[], params[])
{
	new giveplayer,otherid,str[128],playerid;
	if(!IRC_IsOp(botid, channel, user)) return false;
	if(sscanf(params, "u", otherid))
	{
	    IRC_GroupSay(groupID, channel, "7Usage: 2!crash <ID/Name>");
	    return true;
	}

	if(otherid == INVALID_PLAYER_ID)
	{
        IRC_GroupSay(groupID, channel, "4Server:3 Player not connected!");
		return 1;
	}

	//GetPlayerName(otherid, giveplayer, sizeof(giveplayer));

	SetPVarInt(otherid, "pBugged", 1);
    new IP[24];
    GetPlayerIp(otherid, IP,sizeof(IP));
	GameTextForPlayer(playerid, "~~555~~J#~~L",6000, 3);
	GameTextForPlayer(playerid, "%%$#@1~555#",6000, 3);
	GameTextForPlayer(playerid, "%%$#@1~555#",6000, 6);

	format(str, sizeof(str),"-Server- Administrator %s(IRC) has crashed %s (%i)", user, giveplayer, otherid);
	SendClientMessageToAll(RED, str);

	format(str, sizeof(str), "4Server:3 Administrator %s(IRC) has crashed %s(%i)", user, giveplayer, otherid);
	IRC_GroupSay(groupID, IRC_CHANNEL, str), IRC_GroupSay(groupID, IRC_CHANNEL, str);

	#pragma unused botid
	return true;
}
IRCCMD:highon(botid, channel[], user[], host[], params[]) {
    if (IRC_IsOp(botid, channel, user))
       {
    new player1, string[128], dsname[MAX_PLAYER_NAME];
    if(sscanf(params,"i",player1)) return IRC_GroupSay(groupID,IRC_CHANNEL, "12USAGE: !highon [playerid]");
    MegaJump[player1] = 1;
	GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "12-Server- You have Enabled MegaJump to %s ",dsname);
    IRC_GroupSay(groupID,IRC_CHANNEL,string);
    GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "-Server- Admin (IRC) Has Enabled the MegaJump for You %s.",dsname);
    SendClientMessage(player1,0x32CD32AA, string);
    }
    return 1;
}
IRCCMD:highoff(botid, channel[], user[], host[], params[]) {
    if (IRC_IsOp(botid, channel, user))
       {
    new player1, string[128], dsname[MAX_PLAYER_NAME];
    if(sscanf(params,"i",player1)) return IRC_GroupSay(groupID,IRC_CHANNEL, "12USAGE: !highoff [playerid]");
    MegaJump[player1] = 0;
	GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "12-Server- You have Disabled MegaJump to %s ",dsname);
    IRC_GroupSay(groupID,IRC_CHANNEL,string);
    GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "-Server- Admin (IRC) Has Disabled the MegaJump for You %s.",dsname);
    SendClientMessage(player1,0x32CD32AA, string);
    }
    return 1;
}
IRCCMD:pm(botid, channel[], user[], host[], params[])
 {
     if (IRC_IsVoice(botid, channel, user))
        {
                new playerid, reason[64];
                if (sscanf(params, "dz", playerid, reason))
                {
                        return IRC_GroupSay(groupID,"channel","!pm <id> <message>");
                }
                if (IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "04* %s has sent a PM to %s from IRC: %s", user, name, reason);
                        IRC_GroupSay(groupID, "channel", msg);
                        format(msg, sizeof(msg), "PM from %s on IRC: %s!", user, reason);
                        SendClientMessage(playerid, 0xFF9900AA, msg);
                }
                else
                {
                    return IRC_GroupSay(groupID,"channel","Wrong ID!");
                }
    }
     return 1;
 }
IRCCMD:announce( botid, channel[], user[], host[], params[])
{
        if(IRC_IsHalfop(botid,channel,user))
        {
            new text[128];
            if(sscanf(params,"s[120]",text)) return IRC_GroupNotice(groupID,user, "SX-Usage: !announce <text>");
            if( 0 > strlen(text) > 140 ) return IRC_GroupNotice(groupID,user,"SX-ERROR Message Size Invalid");
            new str[150];
            GameTextForAll(text,7600,3);
            format(str,64,"03>>-Server- Admin (%s) Success Announcment: %s",text);
            IRC_GroupSay(groupID,IRC_CHANNEL,str);
        }
        return 1;
}
IRCCMD:ann( botid, channel[], user[], host[], params[])
{
        if(IRC_IsHalfop(botid,channel,user))
        {
            new text[128];
            if(sscanf(params,"s[120]",text)) return IRC_GroupNotice(groupID,user, "SX-Usage: !ann <text>");
            if( 0 > strlen(text) > 140 ) return IRC_GroupNotice(groupID,user,"SX-ERROR Message Size Invalid");
            new str[150];
            GameTextForAll(text,7600,3);
            format(str,64,"02-Server- Admin (%s) Success Announced: %s",text);
            IRC_GroupSay(groupID,IRC_CHANNEL,str);
        }
        return 1;
}
IRCCMD:an( botid, channel[], user[], host[], params[])
{
        if(IRC_IsHalfop(botid,channel,user))
        {
            new text[128];
            if(sscanf(params,"s[120]",text)) return IRC_GroupNotice(groupID,user, "SX-Usage: !ann <text>");
            if( 0 > strlen(text) > 140 ) return IRC_GroupNotice(groupID,user,"SX-ERROR Message Size Invalid");
            new str[150];
            GameTextForAll(text,7600,3);
            format(str,64,"02-Server- Admin (%s) Success Announced: %s",text);
            IRC_GroupSay(groupID,IRC_CHANNEL,str);
        }
        return 1;
}
IRCCMD:tp( botid, channel[], user[], host[], params[] )
{
    new tempstr[128], string[200], count, name[24];
    for( new i ,slots = GetMaxPlayers(); i < slots; i++ )
    {
        if(IsPlayerConnected(i))
        {
            count++;
            GetPlayerName(i, name, sizeof(name));
            format(tempstr, sizeof(tempstr), "%s , %s", tempstr, name);
        }
    }
    if(count)
    {
        format(string, sizeof(string), "-Server- Connected Players [%d/%d] :- %s", count, GetMaxPlayers(), tempstr);
        IRC_Say(botid, channel, string);
        }
        else IRC_Say(botid, channel, "No players are now online.");
    return 1;
}
IRCCMD:players( botid, channel[], user[], host[], params[] )
{
    new tempstr[128], string[200], count, name[24];
    for( new i ,slots = GetMaxPlayers(); i < slots; i++ )
    {
        if(IsPlayerConnected(i))
        {
            count++;
            GetPlayerName(i, name, sizeof(name));
            format(tempstr, sizeof(tempstr), "%s , %s", tempstr, name);
        }
    }
    if(count)
    {
        format(string, sizeof(string), "-Server- Connected Players [%d/%d] :- %s", count, GetMaxPlayers(), tempstr);
        IRC_Say(botid, channel, string);
        }
        else IRC_Say(botid, channel, "No players are now online.");
    return 1;
}
IRCCMD:playerlist( botid, channel[], user[], host[], params[] )
{
    new tempstr[128], string[200], count, name[24];
    for( new i ,slots = GetMaxPlayers(); i < slots; i++ )
    {
        if(IsPlayerConnected(i))
        {
            count++;
            GetPlayerName(i, name, sizeof(name));
            format(tempstr, sizeof(tempstr), "%s , %s", tempstr, name);
        }
    }
    if(count)
    {
        format(string, sizeof(string), "-Server- Connected Players [%d/%d] :- %s", count, GetMaxPlayers(), tempstr);
        IRC_Say(botid, channel, string);
        }
        else IRC_Say(botid, channel, "No players are now online.");
    return 1;
}
IRCCMD:respawncars(botid, channel[], user[], host[], params[])
{
        new string1[128], string2[128];

        if (IRC_IsOp(botid, channel, user))
        {
                for(new i = 1; i <= MAX_VEHICLES; i++)
                {
                        SetVehicleToRespawn(i);
                }
                format(string1, 128, "-Server- Admin %s has Respawned all vehicles", user);
                format(string2, 128, "-Server- Admin %s has Respawned all vehicles", user);

                IRC_GroupSay(groupID, channel, string1);
                SendClientMessageToAll(0xD2691EAA, string2);
        }
        return 1;
}
IRCCMD:deagletime(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You Gave all Players Desert Deagle (500 Ammo).");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); GivePlayerWeapon(i,24,500);}}
		return GameTextForAll("~y~Desert Deagle ~n~Time", 3000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}
IRCCMD:sawntime(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You Gave all Players Sawn off shotgun (900 Ammo).");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); GivePlayerWeapon(i,26,900);}}
		return GameTextForAll("~y~Sawn off Shotgun ~n~Time", 3000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}
IRCCMD:miniguntime(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You Gave all Players Minigun (1000 Ammo).");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); GivePlayerWeapon(i,38,1000);}}
		return GameTextForAll("~y~Minigun ~n~Time", 3000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}
IRCCMD:snipertime(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You Gave all Players Sniper (100 Ammo).");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); GivePlayerWeapon(i,34,100);}}
		return GameTextForAll("~y~Sniper ~n~Time", 3000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}
IRCCMD:mtime(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You Gave all Players M4 (600 Ammo).");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); GivePlayerWeapon(i,31,600);}}
		return GameTextForAll("~y~M4 ~n~Time", 3000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}
IRCCMD:givedeagle(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			format(msg, sizeof(msg), "-Server- %s gave a Desert Deagle to %s For reason: %s", user, pname, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s gave a Desert Deagle to %s For reason: %s", user, pname, reason);
            //GameTextForPlayer(playerid,"~y~Desert Deagle ~n~Kill Time!",5000,3);
			SendClientMessageToAll(0xFF0080FF, msg);
			GivePlayerWeapon(playerid,24,500);
		}
	}
	return 1;
}
IRCCMD:giverocket(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			format(msg, sizeof(msg), "-Server- %s gave a Rocket to %s For reason: %s", user, pname, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s gave a Rocket to %s For reason: %s", user, pname, reason);
	        //GameTextForPlayer(playerid,"~y~Rocket ~n~Kill Time!",5000,3);
			SendClientMessageToAll(0xFF0080FF, msg);
			GivePlayerWeapon(playerid,35,10);
		}
	}
	return 1;
}
IRCCMD:disableautofix(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	new Float:x;
	new Float:y;
	new Float:z;
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			GetPlayerPos(playerid, x, y, z);
			format(msg, sizeof(msg), "-Server- %s AutoFix has been Disabled by Admin %s on IRC | Reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s AutoFix has been Disabled by Admin %s on IRC | Reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
            SetVehicleHealth(GetPlayerVehicleID(playerid),1000);
		}
	}
	return 1;
}
IRCCMD:slap(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        new player1;

        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- %s has been Slapped by Admin %s on IRC | Reason: %s", name, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s Has been Slapped by Admin %s on IRC | Reason: %s", name, user, reason);
                        SendClientMessageToAll(0xFF9900AA, msg);
                        GameTextForPlayer(playerid,"~y~SLAPPED!", 2000, 3);

                        new Float:Health;
                        new Float:x, Float:y, Float:z;
                        GetPlayerHealth(player1,Health);
                        SetPlayerHealth(player1,Health-25);
                        GetPlayerPos(player1,x,y,z);
                        SetPlayerPos(player1,x,y,z+7);
                        PlayerPlaySound(playerid,1190,0.0,0.0,0.0);
                        PlayerPlaySound(player1,1190,0.0,0.0,0.0);
                }
        }
        return 1;
}
IRCCMD:spawn(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- %s Has been Spawned by Admin %s on IRC | Reason: %s", name, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s Has been Spawned by Admin %s on IRC | Reason: %s", name, user, reason);
                        SendClientMessageToAll(0xD2691EAA, msg);
                        SpawnPlayer(playerid);
                }
        }
        return 1;
}
IRCCMD:hug(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        new Float:Health;
                        GetPlayerHealth(playerid,Health);
                        SetPlayerHealth(playerid,Health-10);
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Hugged %s ", user, name, Health);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Hugged %s [ -10 Health ] ", user, name, Health);
                        SendClientMessageToAll(0xFF9900AA, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Hugged You [ -10 Health ] ", user, name, Health);
                        SendClientMessage(playerid,0xFF9900AA, msg);
                        GameTextForPlayer(playerid,"~y~HUGGED!", 2000, 3);
                }
        }
        return 1;
}
IRCCMD:enablegodmode(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsOp(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s has Enabled GodMode For %s (IRC)", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s has Enabled GodMode For %s (IRC)", user, name);
                        SendClientMessageToAll(0xD2691EAA, msg);
                        SetPlayerHealth(playerid,9999999);
                }
        }
        return 1;
}
IRCCMD:akill(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsOp(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s Killed %s on IRC", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s Killed %s on IRC", user, name);
                        SendClientMessageToAll(0xD2691EAA, msg);
                        SetPlayerHealth(playerid,0);
                        SetPlayerArmour(playerid,0);
                }
        }
        return 1;
}
IRCCMD:skill(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsOp(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s You Silently Killed %s on IRC", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        SetPlayerHealth(playerid,0);
                        SetPlayerArmour(playerid,0);
                }
        }
        return 1;
}
IRCCMD:disablegodmode(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsOp(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s Disabled GodMode for %s on IRC", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s Disabled GodMode for %s on IRC", user, name);
                        SendClientMessageToAll(0xD2691EAA, msg);
                        SetPlayerHealth(playerid,99);
                }
        }
        return 1;
}
IRCCMD:heal(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s Has Healed %s", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s Has Healed You", user, name);
                        SendClientMessage(playerid,0xD2691EAA, msg);
                        SetPlayerHealth(playerid,100);
                }
        }
        return 1;
}
IRCCMD:force(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s Has Forced %s to Class selection", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s Has Forced You to Class selection", user, name);
                        SendClientMessage(playerid,0xFF9900AA, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s Forced %s to Class selection (IRC)", user, name);
                        SendClientMessageToAll(0xD2691EAA, msg);
           		        SetPlayerHealth(playerid,0);
		                ForceClassSelection(playerid);
                }
        }
        return 1;
}
IRCCMD:armour(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s Has given Armour to %s", user, name);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s Has given You Armour", user, name);
                        SendClientMessage(playerid,0xD2691EAA, msg);
                        SetPlayerArmour(playerid,100);
                }
        }
        return 1;
}
IRCCMD:poke(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        new Float:Health;
                        GetPlayerHealth(playerid,Health);
                        SetPlayerHealth(playerid,Health-10);
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Poked %s ", user, name, Health);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Poked %s ", user, name, Health);
                        SendClientMessageToAll(0xFF9900AA, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Poked You  ", user, name, Health);
                        SendClientMessage(playerid,0xFF9900AA, msg);
                        GameTextForPlayer(playerid,"~y~POKED!", 2000, 3);
                }
        }
        return 1;
}
IRCCMD:lick(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        new Float:Health;
                        GetPlayerHealth(playerid,Health);
                        SetPlayerHealth(playerid,Health-10);
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Licked %s [ -10 Health ] ", user, name, Health);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Licked %s [ -10 Health ] ", user, name, Health);
                        SendClientMessageToAll(0xFF9900AA, msg);
                        format(msg, sizeof(msg), "-Server- Admin %s (IRC) has Licked You [ -10 Health ] ", user, name, Health);
                        SendClientMessage(playerid,0xFF9900AA, msg);
                        //GameTextForPlayer(playerid,"~y~Poked!,4,3000");
                }
        }
        return 1;
}
IRCCMD:disarm(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- %s has been Disarmed by Admin %s on IRC | Reason: %s", name, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s has been Disarmed by Admin %s on IRC | Reason: %s", name, user, reason);
                        SendClientMessageToAll(0x09F7DFC8, msg);
                        ResetPlayerWeapons(playerid);
                }
        }
        return 1;
}
IRCCMD:resetcash(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsOp(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- %s Cash Has Been Reseted By Admin %s (IRC) | Reason: %s", name, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s Cash Has Been Reseted By Admin %s (IRC) | Reason: %s", name, user, reason);
                        SendClientMessageToAll(0xFF0000C8, msg);
                        ResetPlayerMoney(playerid);
                }
        }
        return 1;
}
IRCCMD:resetstats(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsAdmin(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], name[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, name, sizeof(name));
                        format(msg, sizeof(msg), "-Server- %s Stats has been Reseted by Admin %s (IRC) | Reason: %s", name, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s Stats has been Reseted by Admin %s (IRC) | Reason: %s", name, user, reason);
                        SendClientMessageToAll(0xFF0000C8, msg);
                        ResetPlayerMoney(playerid);
                        SetPlayerScore(playerid,0);
                        SetPlayerColor(playerid,0x800080AA);
                        SetPlayerSkin(playerid,230);
                }
        }
        return 1;
}
IRCCMD:repair(botid, channel[], user[], host[], params[])
{
        // Check if the user is at least a halfop in the channel
        if (IRC_IsHalfop(botid, channel, user))
        {
                new playerid;
                // Check if the user at least entered a player ID
                if (sscanf(params, "d", playerid)) return IRC_GroupSay(groupID, channel, "Syntax: !repair playerid");
                // Check if the player is connected
                if (IsPlayerConnected(playerid))
                {
                        // warns the player
                        // Echo the formatted message
                        if(IsPlayerInAnyVehicle(playerid))
                        {
                                new msg[128], name[MAX_PLAYER_NAME];
                                GetPlayerName(playerid, name, sizeof(name));
                                format(msg, sizeof(msg), "05,11-Server- %s Has Repaired %s's vehicle on IRC.", user, name);
                                IRC_GroupSay(groupID, channel, msg);
                                format(msg, sizeof(msg), "-Server- %s Has Repaired %s's vehicle on IRC.", user, name);
                                SendClientMessageToAll(0x8000FFC8, msg);
                           	    RepairVehicle(GetPlayerVehicleID(playerid));
                        }
                        else return IRC_GroupSay(groupID, channel, "This player isn't in a vehicle");
                }
        }
        return 1;
}
IRCCMD:flip(botid, channel[], user[], host[], params[])
{
	// Check if the user is at least a halfop in the channel
	if (IRC_IsHalfop(botid, channel, user))
	{
		new playerid;
		// Check if the user at least entered a player ID
		if (sscanf(params, "d", playerid)) return IRC_GroupSay(groupID, channel, "Usage: !flip playerid");
		// Check if the player is connected
		if (IsPlayerConnected(playerid))
		{
			// Echo the formatted message
			if(IsPlayerInAnyVehicle(playerid))
			{
				new msg[128], name[MAX_PLAYER_NAME], Veh, Float:X, Float:Y, Float:Z, Float:A;
				GetPlayerName(playerid, name, sizeof(name));
				format(msg, sizeof(msg), "02-Server Server Admin %s [IRC] Has flipped %s's vehicle.", user, name);
				IRC_GroupSay(groupID, channel, msg);
				format(msg, sizeof(msg), "-Server Server Admin %s [IRC] Has flipped %s's vehicle.", user, name);
				SendClientMessageToAll(0x8000FFC8, msg);
				GetPlayerPos(playerid, X, Y, Z);
				Veh = GetPlayerVehicleID(playerid);
				GetVehicleZAngle(Veh, A);
				SetVehiclePos(Veh, X, Y, Z);
				SetVehicleZAngle(Veh, A);
				SetVehicleHealth(Veh,1000.0);
				GameTextForPlayer(playerid, "~y~Vehicle ~n~Flipped", 3000, 3);
			}
			else return IRC_GroupSay(groupID, channel, "This player isn't in any vehicle");
		}
	}
	return 1;
}
IRCCMD:giveinfernus(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	new Float:x;
	new Float:y;
	new Float:z;
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			GetPlayerPos(playerid, x, y, z);
			format(msg, sizeof(msg), "-Server- %s has been given a Infernus by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been given a Infernus by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
			CreateVehicle(411, x, y, z, 82.2873, 6, 3, 3000); //Change any of these if you want, don't forget to change the SendClientMessage if you change the car! :P
		}
	}
	return 1;
}
IRCCMD:giveturismo(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	new Float:x;
	new Float:y;
	new Float:z;
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			GetPlayerPos(playerid, x, y, z);
			format(msg, sizeof(msg), "-Server- %s has been given a Turismo by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been given a Turismo by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
			CreateVehicle(451, x, y, z, 82.2873, 6, 3, 3000); //Change any of these if you want, don't forget to change the SendClientMessage if you change the car! :P
		}
	}
	return 1;
}
IRCCMD:givenrg(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	new Float:x;
	new Float:y;
	new Float:z;
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			GetPlayerPos(playerid, x, y, z);
			format(msg, sizeof(msg), "-Server- %s has been given a NRG-500 by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been given a NRG-500 by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
			CreateVehicle(522, x, y, z, 82.2873, 6, 3, 3000); //Change any of these if you want, don't forget to change the SendClientMessage if you change the car! :P
		}
	}
	return 1;
}
IRCCMD:givemonster(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	new Float:x;
	new Float:y;
	new Float:z;
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			GetPlayerPos(playerid, x, y, z);
			format(msg, sizeof(msg), "-Server- %s has been given a Monster by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been given a Monster by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
			CreateVehicle(411, x, y, z, 82.2873, 6, 3, 3000); //Change any of these if you want, don't forget to change the SendClientMessage if you change the car! :P
		}
	}
	return 1;
}
IRCCMD:givehydra(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	new Float:x;
	new Float:y;
	new Float:z;
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			GetPlayerPos(playerid, x, y, z);
			format(msg, sizeof(msg), "-Server- %s has been given a Hydra by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been given a Hydra by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
			CreateVehicle(520, x, y, z, 82.2873, 6, 3, 3000); //Change any of these if you want, don't forget to change the SendClientMessage if you change the car! :P
		}
	}
	return 1;
}
IRCCMD:warn(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}
    if (IRC_IsHalfop(botid, channel, user))
	{
		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			format(msg, sizeof(msg), "-Server- %s has been Warned by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been Warned by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0080FF, msg);
			//Simple warn by NoahF. :)
		}
	}
	return 1;
}
IRCCMD:disablestuntbonus(botid, channel[], user[], host[], params[])
{
        new string31[128];
        new string32[128];

        if (IRC_IsHalfop(botid, channel, user))
        {
                format(string31, 128, "-Server- Admin %s has Disabled stunt Bonus for everyone!");
                format(string32, 128, "-Server- Admin %s has disabled Stunt Bonus for everyone!");

                IRC_GroupSay(groupID, channel, string31);

                SendClientMessageToAll(0xFF0000C8, string32);
                EnableStuntBonusForAll(false);
        }
        return 1;
}
//DisableStuntBonus by Noah.

IRCCMD:enablestuntbonus(botid, channel[], user[], host[], params[])
{
        new string33[128];
        new string34[128];

        if (IRC_IsHalfop(botid, channel, user))
        {
                format(string33, 128, "-Server- Admin %s has Enabled Stunt bonus for everyone!");
                format(string34, 128, "-Server- Admin %s has Enabled Stunt bonus for everyone!");

                IRC_GroupSay(groupID, channel, string33);

                SendClientMessageToAll(0x00FF00C8, string34);
                EnableStuntBonusForAll(true);
        }
        return 1;
}
IRCCMD:enablehydra(botid, channel[], user[], host[], params[]) {
    if (IRC_IsOp(botid, channel, user))
       {
    new player1, string[128], dsname[MAX_PLAYER_NAME];
    if(sscanf(params,"i",player1)) return IRC_GroupSay(groupID,IRC_CHANNEL, "12USAGE: !enablehydra [playerid]");
    HydraEnabled[player1] = 1;
	GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "15-Server- You have Enabled Hydra for %s ",dsname);
    IRC_GroupSay(groupID,IRC_CHANNEL,string);
    GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "-Server- Admin (IRC) Has Enabled the Hydra for you %s.",dsname);
    SendClientMessage(player1,0x32CD32AA, string);
    }
    return 1;
}
IRCCMD:disablehydra(botid, channel[], user[], host[], params[]) {
    if (IRC_IsOp(botid, channel, user))
       {
    new player1, string[128], dsname[MAX_PLAYER_NAME];
    if(sscanf(params,"i",player1)) return IRC_GroupSay(groupID,IRC_CHANNEL, "12USAGE: !disablehydra [playerid]");
    HydraEnabled[player1] = 0;
	GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "12-Server- You have Disabled Hydra for %s ",dsname);
    IRC_GroupSay(groupID,IRC_CHANNEL,string);
    GetPlayerName(player1, dsname, sizeof(dsname));
	format(string, sizeof(string), "-Server- Admin (IRC) Has Disabled the Hydra for you %s.",dsname);
    SendClientMessage(player1,0x32CD32AA, string);
    }
    return 1;
}
IRCCMD:help(conn, channel[], user[], message[])
{
        #pragma unused message
        IRC_Say(conn, channel, "02***  If you are user use !cmds to read server commands."); //replace
        IRC_Say(conn, channel, "02***  My Server IP Is : yourserverip:7777 ."); //replace
        IRC_Say(conn, channel, "02***  Server Website : yourwebsite!"); //replace
        IRC_Say(conn, channel, "02***  Server Forum : yourforum!"); //replace
        return 1;
}

IRCCMD:rules(conn, channel[], user[], message[])
{
        #pragma unused message
        IRC_Say(conn, channel, "04***  Replace with your rules."); //replace
        IRC_Say(conn, channel, "04***  Replace with your rules."); //replace
        IRC_Say(conn, channel, "04***  Replace with your rules"); //replace
        return 1;
}
IRCCMD:unban(botid, channel[], user[], host[], params[])
{

	if(IRC_IsOp(botid,channel,user))
	{
		new cmd[128];
		format(cmd,sizeof cmd,"unban %s",params);
		SendRconCommand(cmd);
        IRC_GroupSay(groupID, channel,"02 03*** 8,2 IRC Unban : This Name Has Been Unbanned.");

	}
	else IRC_GroupSay(groupID, channel,"4Error: You must be Op to use this command.");
	return 1;
}
IRCCMD:unbanip(botid, channel[], user[], host[], params[])
{

	if(IRC_IsOp(botid,channel,user))
	{
		new cmd[128];
		format(cmd,sizeof cmd,"unbanip %s",params);
		SendRconCommand(cmd);
        IRC_GroupSay(groupID, channel,"02 03-Server- 8,2 IRC Unban IP : This IP Has Been IP Unbanned.");

	}
	else IRC_GroupSay(groupID, channel,"4Error: You must be Op to use this command.");
	return 1;
}
IRCCMD:credits(conn, channel[], user[], message[])
{
   #pragma unused message
   IRC_Say(conn, channel,"06Ultraz IRC System , SA:MP Forum , Created by Ultraz :::"); // dont change
}
IRCCMD:gmx(botid, channel[], user[], host[], params[])
{

	if(IRC_IsAdmin(botid,channel,user))
	{
        SendClientMessageToAll(0xD2691EAA, "Server is restarting now (IRC)");
		new cmd[128];
		format(cmd,sizeof cmd,"gmx",params);
		SendRconCommand(cmd);
        IRC_GroupSay(groupID, channel,"02 03-Server- 8,2 IRC Server Restart : Server is restarting now.");

	}
	else IRC_GroupSay(groupID, channel,"4Error: You must be Admin to use this command.");
	return 1;
}
IRCCMD:hostname(botid, channel[], user[], host[], params[])
{

	if(IRC_IsAdmin(botid,channel,user))
	{
		new cmd[128];
		format(cmd,sizeof cmd,"hostname %s",params);
		SendRconCommand(cmd);
		IRC_GroupSay(groupID, channel,"3Server Hostname Set.");

	}
	else IRC_GroupSay(groupID, channel,"4Error: You must be Managment to use this command.");
	return 1;
}
IRCCMD:healall(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You have healed all the players (100.0 hp).");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); SetPlayerHealth(i,100.0);}}
		return GameTextForAll("~green~Free Health!", 2000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}

IRCCMD:armourall(botid, channel[], user[], host[], params[]) {
    #pragma unused params
	if(IRC_IsHalfop(botid, channel, user)) {
		IRC_GroupSay(groupID,IRC_CHANNEL, "3-Server- You have given all the players an Armour of 100.0.");
	   	for(new i = 0; i < MAX_PLAYERS; i++) {
			if(IsPlayerConnected(i)) {
				PlayerPlaySound(i,1057,0.0,0.0,0.0); SetPlayerArmour(i,100.0);}}
		return GameTextForAll("~green~Free Armour!", 2000, 3);
	} else return IRC_GroupSay(groupID,IRC_CHANNEL, "4ERROR: You must have Half OP to use this command");}

IRCCMD:getid(botid, channel[], user[], host[], params[]) {
	if(isnull(params)) return IRC_GroupSay(groupID,IRC_CHANNEL,"3Usage: !getid [part of nick]");
	new found, string[128], playername[MAX_PLAYER_NAME];
	format(string,sizeof(string),"3Searched for: \"%s\"",params);
 	IRC_GroupSay(groupID,IRC_CHANNEL,string);
	for(new i=0; i <= MAX_PLAYERS; i++){
		if(IsPlayerConnected(i)){
	  		GetPlayerName(i, playername, MAX_PLAYER_NAME);
			new namelen = strlen(playername);
			new bool:searched=false;
	    	for(new pos=0; pos <= namelen; pos++){
				if(searched != true){
					if(strfind(playername,params,true) == pos){
		                found++;
						format(string,sizeof(string),"10>> Player whose name is %s 10has the ID: %d",playername,i);
						IRC_GroupSay(groupID,IRC_CHANNEL,string);
						searched = true;}}}}}
	if(found == 0) IRC_GroupSay(groupID,IRC_CHANNEL,"4No players have this name ");
	return 1;}
	// if you have vip system use this , if you dont have delete the lines (  1851 - 1868 )
IRCCMD:vip(botid, channel[], user[], host[], params[])
{
	// Check if the user has at least voice in the channel
	if (IRC_IsVoice(botid, channel, user))
	{
		// Check if the user entered any text
		if (!isnull(params))
		{
			new msg[128];
			// Echo the formatted message
			format(msg, sizeof(msg), "03VIP Player %s on IRC: %s", user, params);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "VIP %s on IRC: %s", user, params);
			SendClientMessageToAll(0x09F7DFC8, msg);
		}
	}
	return 1;
}
IRCCMD:clearchat(conn, channel[], user[], message[])
{
        if(IRC_IsHalfop(conn, channel, user) == 0) return IRC_Say(conn, channel, "Invalid Level");
        {
        for( new i = 0; i <= 100; i ++ ) SendClientMessageToAll(0xFFFFFF, "" );
        SendClientMessageToAll(0xD2691EAA, "Chat has Been Cleared by an Admin");
        }
        #pragma unused message
        return 1;
}

IRCCMD:freeze(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], pname[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, pname, sizeof(pname));
                        format(msg, sizeof(msg), "-Server- %s has been Frozen by Admin %s on IRC for reason: %s", pname, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s has been Frozen by Admin %s on IRC for reason: %s", pname, user, reason);
                        SendClientMessageToAll(0xFF0000C8, msg);
                        //Freeze.
                        TogglePlayerControllable(playerid, 0);
                }
        }
        return 1;
}

IRCCMD:unfreeze(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], pname[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, pname, sizeof(pname));
                        format(msg, sizeof(msg), "-Server- %s has been Unfrozen by Admin %s on IRC for reason: %s", pname, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s has been Unfrozen by Admin %s on IRC for reason: %s", pname, user, reason);
                        SendClientMessageToAll(0x09F7DFC8, msg);
                        TogglePlayerControllable(playerid, 1);
                }
        }
        return 1;
}
IRCCMD:explode(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        new player1;
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], pname[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, pname, sizeof(pname));
                        format(msg, sizeof(msg), "-Server- %s has been exploded by Admin %s on IRC for reason: %s", pname, user, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "-Server- %s has been exploded by Admin %s on IRC for reason: %s", pname, user, reason);
                        SendClientMessageToAll(0x09F7DFC8, msg);
                        new Float:x, Float:y, Float:z;
                        GetPlayerPos(player1,x,y,z);
                        CreateExplosion(x, y, z, 0, 10.0);
                }
        }
        return 1;
}
IRCCMD:sexplode(botid, channel[], user[], host[], params[])
{
        new playerid, reason[64];
        new player1;
        //Playerid
        if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
        {
                return 1;
        }
        if (IRC_IsHalfop(botid, channel, user))
        {
                if(IsPlayerConnected(playerid))
                {
                        new msg[128], pname[MAX_PLAYER_NAME];
                        GetPlayerName(playerid, pname, sizeof(pname));
                        format(msg, sizeof(msg), "-Server- Admin %s You have Silently Exploded %s : Reason : %s", user, pname, reason);
                        IRC_GroupSay(groupID, channel, msg);
                        new Float:x, Float:y, Float:z;
                        GetPlayerPos(player1,x,y,z);
                        CreateExplosion(x, y, z, 0, 10.0);
                }
        }
        return 1;
}
IRCCMD:weapscheck(botid, channel[], user[], host[], params[])
{
    if (IRC_IsHalfop(botid, channel, user))
    {
        new playerid;
        if (sscanf(params, "dS", playerid))
        {
            return 1;
        }
        if (IsPlayerConnected(playerid))
        {
            new msg[128], szWeaponName[ 20 ];
            new weapons[13][2];
            format(msg, sizeof(msg), "03-Server- Player Weapons Used: ");
            for (new i = 0; i < 13; i++)
            {
                GetPlayerWeaponData(playerid, i, weapons[i][0], weapons[i][1]); //added ', i' as you need the slot argument too - this wasn't here before
                GetWeaponName( weapons[ i ][ 0 ], szWeaponName, sizeof( szWeaponName ));
                format( msg, sizeof( msg ), "%s%s, ", msg, szWeaponName );
            }
            strdel( msg, strlen( msg ) - 2, strlen( msg )); //remove the last comma and space
            IRC_GroupSay(groupID, channel, msg);
        }
    }
    return 1;
}
IRCCMD:fuck(botid, channel[], user[], host[], params[])
{
	new playerid, reason[64];
	//Playerid
	if (sscanf(params, "dS(No reason.)[64]", playerid, reason))
	{
		return 1;
	}

	if(IRC_IsHalfop(botid, channel, user))
	{

		if(IsPlayerConnected(playerid))
		{
			new msg[128], pname[MAX_PLAYER_NAME];
			GetPlayerName(playerid, pname, sizeof(pname));
			format(msg, sizeof(msg), "-Server- %s has been Fucked up by Admin %s on IRC for reason: %s", pname, user, reason);
			IRC_GroupSay(groupID, channel, msg);
			format(msg, sizeof(msg), "-Server- %s has been Fucked up by Admin %s on IRC for reason: %s", pname, user, reason);
			SendClientMessageToAll(0xFF0000C8, msg);
			SetPlayerDrunkLevel(playerid, 50000);
			SetPlayerColor(playerid, 0xFF00FFC8);
			SetPlayerHealth(playerid, 0.2);
			ResetPlayerWeapons(playerid);
			GivePlayerMoney(playerid, -10000);
			SetPlayerSkin(playerid, 77);
		}
	}
	return 1;
}
IRCCMD:admin(botid, channel[], user[], host[], params[])
{
        if (IRC_IsHalfop(botid, channel, user))
        {

                if (!isnull(params))
                {
                        new msg[128];

                        format(msg, sizeof(msg), "14Admin on IRC: %s", params);
                        IRC_GroupSay(groupID, channel, msg);
                        format(msg, sizeof(msg), "Admin on IRC: %s", params);
                        SendClientMessageToAll(0x10F441AA, msg);
                }
        }
        return 1;
}
