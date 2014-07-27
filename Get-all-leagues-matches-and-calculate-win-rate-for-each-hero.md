We want to get some league statistic for each hero. For this time we calculate win rate.
> Code on this page just shows the way and isn't canonical example of the  best code writing practices.

```php
<?php
require_once('config.php');

$leagues_mapper_web = new leagues_mapper_web();
$leagues = $leagues_mapper_web->load();
$leagues_mapper_db = new leagues_mapper_db();
$leagues_mapper_db->save($leagues[29]);

$matches_mapper_web = new matches_mapper_web();
$matches_mapper_web->set_league_id(29); // 29 - league identifier (Star Series V)
// Loads matches info and saves them to database
// This part can be moved to a separate file
$last_match_id = null;
$all_are_loaded = false;
while (!$all_are_loaded) {
    if (!is_null($last_match_id)) {
        $matches_mapper_web->set_start_at_match_id($last_match_id - 1);
    }
    $matches_short_info = $matches_mapper_web->load();
    $matches = array();
    if (!count($matches_short_info))  {
        $all_are_loaded = true;
    }
    foreach ($matches_short_info as $key=>$match_short_info) {
        if (!match_mapper_db::match_exists($key)) {
            $match_mapper = new match_mapper_web($key);
            $match = $match_mapper->load();
            $match_mapper_db = new match_mapper_db();
            $match_mapper_db->save($match);
            $last_match_id = $match->get('match_id');
        }
        else {
            $all_are_loaded = true;
        }
    }
}
// Loads info about heroes(will be better to do this once, to save received data and to avoid to many API-requests too many API-requests)
$heroes_mapper = new heroes_mapper();
$heroes_data = $heroes_mapper->load();

// Loads info about matches from our local db
$matches_mapper_db = new matches_mapper_db();
$matches = $matches_mapper_db->set_league_id(29)->load(); // 29 - league identifier (Star Series V)
/*
 *  array of win rates statistics
 * format: key - hero_id, value - array ('wins'=>..., 'loses'=>...)
 */
$heroes = array();
// Processes each match
foreach($matches as $match) {
    // Gets all slots from the match
    $slots = $match->get_all_slots();
    // Processes each slot
    foreach($slots as $slot) {
        // If such a hero appears first time we have to make "basic initialization"
        if (!isset($heroes[$slot->get('hero_id')])) {
            $heroes[$slot->get('hero_id')] = array('wins' => 0, 'loses' => 0);
        }
        // hero wins if match field radiant_win is true and its player_slot < 5 OR radiant_win is false and its player_slot > 5. This boolean expression can be written with negative and xor (as you can see below)
        if (!($match->get('radiant_win') ^ ($slot->get('player_slot') < 5))) {
            $heroes[$slot->get('hero_id')]['wins']++;
        }
        else {
            $heroes[$slot->get('hero_id')]['loses']++;
        }
    }
}
// We want to sort our heroes statistics by number of matches desc
function cmp($a, $b) {
    $c_a = $a['wins'] + $a['loses'];
    $c_b = $b['wins'] + $b['loses'];
    if ($c_a < $c_b) {
        return 1;
    }
    else {
        return -1;
    }
    return 0;
}
// just sorting
uasort($heroes, 'cmp');

// some weird (for OOP-fans :) ) output (where php and html are intertwined)
echo '<table>';
foreach($heroes as $hero_id=>$hero_stats) {
    echo '<tr><td>'.($heroes_data[$hero_id]['localized_name']?$heroes_data[$hero_id]['localized_name']:$hero_id).'</td><td>'.($hero_stats['wins']+$hero_stats['loses']).'</td><td>'.$hero_stats['wins'].'</td><td>'.round($hero_stats['wins']/($hero_stats['wins']+$hero_stats['loses'])*100, 2).'</td></tr>';
}
echo '</table>';
```
Thats all - we got what we want