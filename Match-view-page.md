## Intro
Let's write code for pages like Dotabuff does. All we need - our API code and styling for it. For styling (just as example) I took code from dota2.com site.
## DEMO
[Click here](http://kronus.me/cn/dota2/match.php)
## Coding
CSS-files:
```html
<link href="http://www.dota2.com/public/css/global.css" rel="stylesheet" type="text/css" />
<link href="http://www.dota2.com/public/css/heropedia.css" rel="stylesheet" type="text/css" />
```
HTML-wrapper:
```html
<div id="bodyContainer">
    <div id="centerColOuter_NoCallout">
        <div id="centerColTopShadow"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_top_shadow.png" width="984" height="25" alt="" /></div>
        <div id="centerColTop"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_top.png" width="984" height="9" alt="" /></div>
        <div id="centerColContainer">
            <div id="centerColContent">
                <div class="redboxOuter"style="margin: 0 auto;">
                    <div class="redboxContent">
                        <div class="redboxTop"></div>
                        <div id="heroPickerInner">
                            <!-- OUR CODE WILL BE THERE -->
                        </div>
                        <div class="redboxBottom"></div>
                    </div>
                </div>
            </div>
        </div>
        <div id="centerColBottom"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_bottom.png" width="984" height="9" alt="" /></div>
        <div id="centerColBottomShadow"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_bottom_shadow.png" width="984" height="25" alt="" /></div>
    </div>
</div>
```
First of all load info about match and players:
```php
<?php
$match_id = 37626434; // default match_id
// user can provide own match_id
if (isset($_GET['match_id'])) {
    $match_id = intval($_GET['match_id']);
}
$match_mapper_web = new match_mapper_web($match_id);
$match = $match_mapper_web->load();
if (is_null($match)) {
    // you should use more correct abort execution in your project
    die('<p>Match does not exists.</p>');
}
$players_mapper_web = new players_mapper_web();
foreach($match->get_all_slots() as $slot) {
    if ($slot->get('account_id') != player::ANONYMOUS) {
        $players_mapper_web->add_id(player::convert_id($slot->get('account_id')));
    }
}
// load info about not anonymous players in the match
$players = $players_mapper_web->load();
```
Now initialize all data from json (if we want use it):
```php
<?php
$heroes = new heroes();
$heroes->parse();

$items = new items();
$items->parse();

$abilities = new abilities();
$abilities->parse();

$mods = new mods();
$mods->parse();

$lobbies = new lobbies();
$lobbies->parse();

$regions = new regions();
$regions->parse();
```
Title:
```php
<h3>Match #<?php echo $match_id; ?> (<?php if($match->get('radiant_win')){echo 'Radiant';}else{echo 'Dire';} echo ' victory'; ?>)</h3>
```
Common match info:
```php
<p>Game Mode - <?php echo $mods->get_field_by_id($match->get('game_mode'), 'name'); ?></p>
<p>Region - <?php echo $regions->get_field_by_id($match->get('cluster'), 'name'); ?></p>
<p>Start Time - <?php echo gmdate('d M Y, H:i:s', strtotime($match->get('start_time'))); ?></p>
<p>Lobby Type - <?php echo $lobbies->get_field_by_id($match->get('lobby_type'), 'name'); ?></p>
<p>Duration - <?php echo gmdate('H:i:s', $match->get('duration')); ?></p>
<p>First Blood Time - <?php echo gmdate('i:s', $match->get('first_blood_time')); ?></p>
<p><a href="dota2://matchid=<?php echo $match_id; ?>">Watch Replay</a></p>
```
Check, if match was played on CM:
```php
<?php
if ($match->get('game_mode') == match::CAPTAINS_MODE) {...}
```
Display picks and bans:
```php
<?php
$picks_bans = $match->get_all_picks_bans_divided();
?>
<div style="float:right;">
    <h2>Picks and Bans</h2>
    <table class="picks_bans"><tr><td style="vertical-align: top;">Bans:<br /><br />Picks:</td>
    <?php
        foreach($picks_bans as $t=>$team) {
            echo '<td>';
            foreach($team as $k_s=>$state) {
                foreach($state as $pick_ban) {
                    ?><img src="<?php echo $heroes->get_img_url_by_id($pick_ban['hero_id']); ?>" alt="" /><?php
                }
                echo '<br /><br />';
            }
            echo '</td>';
}
?>
</tr></table>
```
Get all slots divided to teams:
```php
<?php
$slots = $match->get_all_slots_divided();
```
And then:
```php
<?php
foreach($slots as $slot) {
    ....
}
```
Player's profile link:
```php
<?php
echo '<a href="'.$players[$steam_id]->get('profileurl').'">'.$players[$steam_id]->get('personaname').'</a>'; // avatar
echo '<a href="'.$players[$steam_id]->get('profileurl').'"><img class="avatar" src="'.$players[$steam_id]->get('avatar').'" alt="'.$players[$steam_id]->get('personaname').'" /></a>'; // nickname
```
Common slot info like gpm, k/d/a:
```php
<td><?php echo $slot->get('level'); ?></td>
<td><?php echo $slot->get('kills'); ?></td>
<td><?php echo $slot->get('deaths'); ?></td>
<td><?php echo $slot->get('assists'); ?></td>
<td><?php echo $slot->get('last_hits'); ?></td>
<td><?php echo $slot->get('denies'); ?></td>
<td><?php echo $slot->get('gold_per_min'); ?></td>
<td><?php echo $slot->get('xp_per_min'); ?></td>
```
Show hero items:
```php
<?php 
for($i=0;$i<=5;$i++) {
    if ($slot->get('item_'.$i)!=items::empty_id) 
        echo '<img src="'.$items->get_img_url_by_id($slot->get('item_'.$i)).'" alt="" />';
}
```
Show additional unit:
```php
<?php
$additional_unit = $slot->get_additional_unit_items();
if(count($additional_unit)) {
	echo 'with '.ucwords(str_replace('_', ' ', $additional_unit['unitname']));
	unset($additional_unit['unitname']);
	foreach($additional_unit as $item) {
		if ($item != items::empty_id) {
			echo '<img src="'.$items->get_img_url_by_id($item).'" alt="" />';
		}
	}
}
```
And finally - abilities upgrade:
```php
<?php
$abilities_upgrade = $slot->get_abilities_upgrade();
foreach($abilities_upgrade as $a_u) {
    echo '<img class="ability" src="'.$abilities->get_img_url_by_id($a_u['ability']).'" title="'.ucwords(str_replace('_', ' ', $abilities->get_field_by_id($a_u['ability'], 'name'))).' Time: '.gmdate('H:i:s', $a_u['time']).' Level: '.$a_u['level'].'" />';
}
```
So, we did this. Now, time for merge all together:
```php
<?php

require_once('config.php');

$match_id = 37626434;

if (isset($_GET['match_id'])) {
    $match_id = intval($_GET['match_id']);
}

$match_mapper_web = new match_mapper_web($match_id);
$match = $match_mapper_web->load();

if (is_null($match)) {
    // in you project you should use more correct abort execution
    die('<p>Match does not exists.</p>');
}

$players_mapper_web = new players_mapper_web();

foreach($match->get_all_slots() as $slot) {
    if ($slot->get('account_id') != player::ANONYMOUS) {
        $players_mapper_web->add_id(player::convert_id($slot->get('account_id')));
    }
}

$players = $players_mapper_web->load();

$heroes = new heroes();
$heroes->parse();

$items = new items();
$items->parse();

$abilities = new abilities();
$abilities->parse();

$mods = new mods();
$mods->parse();

$lobbies = new lobbies();
$lobbies->parse();

$regions = new regions();
$regions->parse();

?>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
        <title>Match info</title>
        <link href="http://www.dota2.com/public/css/global.css" rel="stylesheet" type="text/css" />
        <link href="http://www.dota2.com/public/css/heropedia.css" rel="stylesheet" type="text/css" />
        <style type="text/css">
            *{color:#ccc;font-size:13px;text-shadow: 1px 1px 1px rgba(0,0,0,0.5);}
            a{color:#A9CF54 !important;}
            h1,h2,h3{text-align: center;}
            h2{font-size:16px;color:#92A525;}
            div#heroPickerInner{padding: 0 20px;}
            img.avatar{width:20px;}
            img.ability{width:24px;margin-right:3px;}
            p{font-family:Tahoma;}
            div.common-stats{margin: 10px 0 0 10px;float:left;padding-right:10px;}
            div.slots-wrapper{background-color:#222; box-shadow:inset 0 0 4px rgba(0,0,0,0.5);padding:5px;}
            table.picks_bans{margin: 20px 20px 0 0;}
            table.slots{border-collapse:collapse;width:100%;position:relative;}
            table.slots tr.slot.odd{background-color:rgba(255, 255, 255, 0.078);}
            table.slots tr.slot.even{background-color:rgba(255, 255, 255, 0.039);}
            table.slots img{box-shadow:0 0 5px rgba(0,0,0,0.5);}
            tr.thead td{font-weight:700;}
            tr.total td{font-weight:700;padding-bottom:20px;}
            td{font-family:Tahoma;text-align:center;padding:2px 5px;}
            td.left{text-align:left;}
            td.abilities{padding-bottom:5px;}
        </style>
    </head>
    <body>
        <div id="bodyContainer">
            <div id="centerColOuter_NoCallout">
                <div id="centerColTopShadow"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_top_shadow.png" width="984" height="25" alt="" /></div>
                <div id="centerColTop"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_top.png" width="984" height="9" alt="" /></div>
                <div id="centerColContainer">
                    <div id="centerColContent">
                        <div class="redboxOuter"style="margin: 0 auto;">
                            <div class="redboxContent">
                                <div class="redboxTop">

                                </div>
                                <div id="heroPickerInner">
                                    <h3>Match #<?php echo $match_id; ?> (<?php if($match->get('radiant_win')){echo 'Radiant';}else{echo 'Dire';} echo ' victory'; ?>)</h3>
                                    <div class="common-stats">
                                        <p>Game Mode - <?php echo $mods->get_field_by_id($match->get('game_mode'), 'name'); ?></p>
                                        <p>Region - <?php echo $regions->get_field_by_id($match->get('cluster'), 'name'); ?></p>
                                        <p>Start Time - <?php echo gmdate('d M Y, H:i:s', strtotime($match->get('start_time'))); ?></p>
                                        <p>Lobby Type - <?php echo $lobbies->get_field_by_id($match->get('lobby_type'), 'name'); ?></p>
                                        <p>Duration - <?php echo gmdate('H:i:s', $match->get('duration')); ?></p>
                                        <p>First Blood Time - <?php echo gmdate('i:s', $match->get('first_blood_time')); ?></p>
                                        <p><a href="dota2://matchid=<?php echo $match_id; ?>">Watch Replay</a></p>
                                    </div>
                                    <?php
                                        if ($match->get('game_mode') == match::CAPTAINS_MODE) {
                                            $picks_bans = $match->get_all_picks_bans_divided();
                                            ?>
                                            <div style="float:right;">
                                                <h2>Picks and Bans</h2>
                                                <table class="picks_bans"><tr><td style="vertical-align: top;">Bans:<br /><br />Picks:</td>
                                                <?php
                                                    foreach($picks_bans as $t=>$team) {
                                                        echo '<td>';
                                                        foreach($team as $k_s=>$state) {
                                                            foreach($state as $pick_ban) {
                                                                ?><img src="<?php echo $heroes->get_img_url_by_id($pick_ban['hero_id']); ?>" alt="" /><?php
                                                            }
                                                            echo '<br /><br />';
                                                        }
                                                        echo '</td>';
                                                    }
                                                ?>
                                                    </tr></table>
                                            </div>
                                            <?php
                                        }
                                    ?>
                                    <div class="slots-wrapper">
                                        <table class="slots">
                                        <?php
                                            $slots = $match->get_all_slots_divided();
                                            foreach($slots as $k=>$team) {
                                                $total = array('level'=>0,'k'=>0,'d'=>0,'a'=>0,'gold'=>0,'lh'=>0,'dn'=>0,'gpm'=>0,'xpm'=>0);
                                                ?>
                                                <tr>
                                                    <td colspan="14">
                                                        <h2>
                                                            The
                                                            <?php
                                                                echo ucwords($k);
                                                                if (!is_null($match->get($k.'_name'))) {
                                                                    echo ' ('.$match->get($k.'_name').')';
                                                                }
                                                            ?>
                                                        </h2>
                                                    </td>
                                                </tr>
                                                <tr class="thead">
                                                    <td class="left" colspan="2">Player</td>
                                                    <td class="left" colspan="2">Hero</td>
                                                    <td>Level</td>
                                                    <td>K</td>
                                                    <td>D</td>
                                                    <td>A</td>
                                                    <td>Gold</td>
                                                    <td>LH</td>
                                                    <td>DN</td>
                                                    <td>GPM</td>
                                                    <td>XPM</td>
                                                    <td class="left">Items</td>
                                                </tr>
                                                <?php
                                                $odd = true;
                                                foreach($team as $slot) {
                                                    $steam_id = player::convert_id($slot->get('account_id'));
                                                    $gold = round($match->get('duration')*$slot->get('gold_per_min') / 60 / 1000, 1);
                                                    $total['level'] += $slot->get('level');
                                                    $total['k'] += $slot->get('kills');
                                                    $total['d'] += $slot->get('deaths');
                                                    $total['a'] += $slot->get('assists');
                                                    $total['gold'] += $gold;
                                                    $total['lh'] += $slot->get('last_hits');
                                                    $total['dn'] += $slot->get('denies');
                                                    $total['gpm'] += $slot->get('gold_per_min');
                                                    $total['xpm'] += $slot->get('xp_per_min');
                                                    ?>
                                                    <tr class="slot <?php echo($odd?'odd':'even'); ?>">
                                                        <td class="left">
                                                            <?php
                                                                if($slot->get('account_id') != player::ANONYMOUS) {
                                                                    echo '<a href="'.$players[$steam_id]->get('profileurl').'"><img class="avatar" src="'.$players[$steam_id]->get('avatar').'" alt="'.$players[$steam_id]->get('personaname').'" /></a>';
                                                                }
                                                            ?>
                                                        </td>
                                                        <td class="left">
                                                            <?php
                                                                if($slot->get('account_id') != player::ANONYMOUS) {
                                                                    echo '<a href="'.$players[$steam_id]->get('profileurl').'">'.$players[$steam_id]->get('personaname').'</a>';
                                                                }
                                                                else {
                                                                    echo 'Anonymous';
                                                                }
                                                            ?>
                                                        </td>
                                                        <td><img src="<?php echo $heroes->get_img_url_by_id($slot->get('hero_id')); ?>" alt="" /></td>
                                                        <td class="left"><strong><?php echo $heroes->get_field_by_id($slot->get('hero_id'), 'localized_name'); ?></strong></td>
                                                        <td><?php echo $slot->get('level'); ?></td>
                                                        <td><?php echo $slot->get('kills'); ?></td>
                                                        <td><?php echo $slot->get('deaths'); ?></td>
                                                        <td><?php echo $slot->get('assists'); ?></td>
                                                        <td><?php echo $gold; ?>k</td>
                                                        <td><?php echo $slot->get('last_hits'); ?></td>
                                                        <td><?php echo $slot->get('denies'); ?></td>
                                                        <td><?php echo $slot->get('gold_per_min'); ?></td>
                                                        <td><?php echo $slot->get('xp_per_min'); ?></td>
                                                        <td class="left"><?php for($i=0;$i<=5;$i++){if ($slot->get('item_'.$i)!=items::empty_id) echo '<img src="'.$items->get_img_url_by_id($slot->get('item_'.$i)).'" alt="" />';}?></td>
                                                    </tr>
                                                    <?php
                                                        $additional_unit = $slot->get_additional_unit_items();
                                                        if(count($additional_unit)) {

                                                    ?>
                                                        <tr class="slot <?php echo($odd?'odd':'even'); ?>">
                                                            <td colspan="3"></td>
                                                            <td class="left" colspan="10"><?php echo 'with '.ucwords(str_replace('_', ' ', $additional_unit['unitname'])); ?></td>
                                                            <td class="left"><?php
                                                                unset($additional_unit['unitname']);
                                                                foreach($additional_unit as $item) {
                                                                    if ($item != items::empty_id) {
                                                                        echo '<img src="'.$items->get_img_url_by_id($item).'" alt="" />';
                                                                    }
                                                                }
                                                                ?></td>
                                                        </tr>
                                                    <?php
                                                       }
                                                    ?>
                                                    <tr class="slot <?php echo($odd?'odd':'even'); ?>">
                                                        <td></td>
                                                        <td class="left abilities" colspan="13">
                                                            <?php
                                                                $abilities_upgrade = $slot->get_abilities_upgrade();
                                                                foreach($abilities_upgrade as $a_u) {
                                                                    echo '<img class="ability" src="'.$abilities->get_img_url_by_id($a_u['ability']).'" title="'.ucwords(str_replace('_', ' ', $abilities->get_field_by_id($a_u['ability'], 'name'))).' Time: '.gmdate('H:i:s', $a_u['time']).' Level: '.$a_u['level'].'" />';
                                                                }
                                                            ?>
                                                        </td>
                                                    </tr>
                                                    <?php
                                                    $odd = !$odd;
                                                }
                                                ?>
                                                <tr class="total">
                                                    <td class="left" colspan="2"></td>
                                                    <td class="left" colspan="2"></td>
                                                    <?php
                                                        foreach($total as $k=>$v) {
                                                            echo '<td>'.$v;
                                                            if ($k === 'gold') {
                                                                echo 'k';
                                                            }
                                                            echo '</td>';
                                                        }
                                                    ?>
                                                    <td class="left"></td>
                                                </tr>
                                                <?php
                                            }
                                        ?>
                                        </table>
                                    </div>
                                </div>
                                <div class="redboxBottom">

                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div id="centerColBottom"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_bottom.png" width="984" height="9" alt="" /></div>
                <div id="centerColBottomShadow"><img src="http://media.steampowered.com/apps/dota2/images/heropedia/centercolbox_bottom_shadow.png" width="984" height="25" alt="" /></div>
            </div>
        </div>
    </body>
</html>
```
## [DEMO](http://kronus.me/cn/dota2/match.php)