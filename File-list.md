While these files are in /Misc/ in the D: drive, these are NOT the files that are read by the client/server. But this is still helpful for documenting what can be changed.

## Slserver/Misc/ZoneStringTables

This is where the text the game uses for quests and dialogue.

101 - 

104 - 

105 -

111 - 

112 -

111 - Talking about what the Travel Center does.

112 -

113 - 

121 - Talking about what the Travel Center does.

124 - Paying to go through a tunnel. 

125 -

128 - Seems to be the same as 133

129 - Talking about what the Travel Center does.

133 - Talking about Thieves, Green and Red Towers.

140 - Doing a test to get a Saphire

142 - Entering the Ancient Ruins of the Lunar people

201 -

202 - 

204 -

205 -

313 - 

315 -

402 - A ghost asks for an item to help them pass on.

403 -

NPC -

NewEventTest -  

Shop - Unknown, it has a lot of names so perhaps the shop owner names? Mostly empty.

TZone1 - Unknown, lots of names, maybe test room? It makes reference to wines that give buffs to things like stats, skills, etc.

Quest - Unknown, mostly junk data.

Quest Sample - Provides a lot of text about presumably (making) new quests.

QuestTest01 -

QuestTest04 - 

## Slserver/Misc

This is where text is for non NPCs, things like item names/description, ability names, etc. Mostly blank means it has a few strings that might be names, or just junk data. This is pulled from the Angel e-book, with translation done with deepl. 

ability_client - The setting of skill attributes, the attack, scope, action, etc. of the skills

ability_part2 - Expanding the skill

Cafefood - Table food name, appearance, quantity, price, etc.

Conversion - The impact of various attribute points on the growth of skill attacks and character life, defense, dodging, etc.

EventDefFuncClient - Unknown

EventDefFuncServer - Unknown

external_jamming_list - Anti cheat, looking for speed

GlobalClientEvent - Record the client's events

GlobalServerEvent - Record the server actions

hair_color - Coloring of hairstyle files through RGB color matching

hair_stylist - Set hairstyles, hair color, gender, and prices for hairdressers in the city

Hairstyle - Various hairstyles corresponding to the gender, hair_stylist.sox hairstyle ID needs to exist here

interior_furniture - The item ID corresponding to several pieces of furniture

interior_room - IDs of several rooms

item_combination -  The probability of success, whether the loss, the number of items needs, etc. 

item_modifier - The setting of the additional attributes of the equipment: such as the material and effect required for the characteristics of the tailor to the clothes

item_set - Categorize multiple item numbers, NPC trading and monster drops corresponding to the item group ID.

itemTable - Properties of items: use level, use effect, whether consumption, items several groups, etc

levelup_ability - Changes in skill attacks after character escalation

lv_db - Points of strength, agility, life, and so on in which each occupation is upgraded under different attributes

LV_EXT_DB - The experience value required for each level to the next level: the less EXT, the faster the upgrade

lvup_db - The growth of points in the case of VG, G, L, and P, that is, the angel's "increase point"

Map_Continent - The connection between maps in the continent

merchant - The game NPC merchant's trade, the item ID is item_set.sox Items in the classification number

minimap - Small map displayed in the top left corner of the game, setting the name of the relevant building and corresponding icon

minigame_interface - It stipulates the number of participants in the angel mini-game, the amount of bets, etc

minigame_rank - Grade evaluation, role unknown.

minigame_slmon - Set the appearance, attack, life, movement, etc. of each piece

minigame_typing - Set the monster ID and movement speed, probability, and length of the phrase in the game.

minigame_typing_balance - Set the typing game monster attacks, effects and duration of items.

minigame_typing_word - The game will randomly produce the text and phrases contained in the file

minigame_UFO - The speed of the UFO egg grab and the frequency of cursor click

Monster- In-game monster properties (level, damage, drop, defense, range of movement)

MONSTER_ATTACK_TYPE - It is not known that there is only one type of attack damage, and it is estimated that it represents physical damage.

MONSTER_MOVE_TYPE - Monsters move speed and time to pursuit

MONSTER_part2 - Every monster's attack

pet_ability - Ability the type of pet (development unfinished)

pet_conversion - Changes in experience, attacks, life recovery, flight, etc. needed for pet growth

pet_motion - Set the duration of pet attacks, free time, pick up items, recovery, etc

prop - Set the type of player action, minimum arrangement, 3D coordinates

prop_set - The ID of the underground building

QuestInfo - Allows you to accept/track quests.

server_list - Server name and its IP address (client valid)

sound - Key sound effects

string_subs - Language filter (18+, most are in Chinese, but there's a lot of messed up stuff)

StringTableKorean - UI, item names, some dialogue. Most strings used in the game is here

StringTableKorean_Tip - Unkown

summon - The attributes of the summoned monsters (intelligence, will, strength, defense, duration)

Tile_FX - The geographical setting of the continent of Anterol: cities, deserts, grasslands, mountains, etc.

weapon_animation_category - Various movements of characters when they take weapons (standing, walking, running, attacking)

whether_forecast - Set the light, density, cloud, fog effect, and classify the number

Whether_forecast2 - Set the light, density, cloud, fog effect with weather number 1001 

Whether_forecast3 - Set the weather number 3001 for light, density, clouds, fog effects

zone - Map type, background music, weather, character light, field of view, map rules

## Additional Notes

merchant.sox,minigame_UFO.sox,Monster Sox They store items, UFO machine items and monster drop items used separately, and their items IDs are allitem_set.soxThe item group ID, and the item group ID is required.itemTable.soxThere is a corresponding item ID. The rare rate of the item (the probability of production = 100% - the rare rate), the reference order isitemTable.sox->item_set.sox-> Use the item group ID file. Similarly, hair type fileshair_stylist.soxEHairstyle.soxThe hairstyle ID is a reference.

lv_db.sox Related to the professional growth of different attributes in the game: warriors, pharmacists, cooks, tailors, technicians, respectively, under the fire attribute, water attribute, wind attribute, electrical attribute, earth attribute, upgrade the number of points obtained by the strength, agility, life, intelligence, and will, divided into VG, G, L, P four levels. VG = very Good, G = Good, L = Low, P = Poor (rarely).

lvup_db.soxI t is set up with the addition points of the VG, G, L, and P levels, such as the frequency of each level of addition when the character level is higher, and there is no incremental point at the 20, 30, 40, 50, 60, 70, 80, 90, 100-150 levels; the frequency of the P-increase point is the lowest, and 1 attribute point can be attached after multiple levels.

zone.sox Decide the map climate, rules. The weather ID is whether_forecast.sox The weather number in the middle is 1001, 2001, 3001, 4001, 4001; the map rules include: map type, map level, skill use, PK is allowed, giving the client great permissions

The SOX file in this directory is basically a text description, and the files at the beginning of the map number, such as: 101Korean.sox401, Korean.sox, etc., are the dialogue of NPCs in the current map. The nes file is related to the NPC's task, the transactional dialogue setting. Other documents are basically not very meaningful, because they are textual descriptions, and have nothing to do with the settings

Regarding the content and numerical meaning of each SOX file, because the amount of data is large, it is more time-consuming to organize, so it is not particularly explained here. Related SOX editing tools, more commonly and useful is the South Palace Chitose wrote in the framework environment running in the cage. However, because of the rules of the game, it is generally more sensitive to the description of SOX. The role of some SOX files is still relatively vague, I only guess from the literal, specific more content needs each person to explore their own, personal ability to limit.