We have full data about several matches in the our db. And we need to calculate win-rates for each heroes in this set of matches.
First of all, load data from the db:
````php
<?php
require_once('config.php');
$matches_mapper_db = new matches_mapper_db();
$matches = $matches_mapper_db->set_league_id(29)->load(); // filter matches - get only Star Series V matches
````
And now calculation:
````php
$heroes = array();
foreach($matches as $match) {
    $slots = $match->get_all_slots();
    foreach($slots as $slot) {
        if (!isset($heroes[$slot->get('hero_id')])) {
            $heroes[$slot->get('hero_id')] = array('wins' => 0, 'loses' => 0);
        }
        if (($match->get('radiant_win') && ($slot->get('player_slot') < 5)) || (!$match->get('radiant_win') && ($slot->get('player_slot') > 5))) {
            $heroes[$slot->get('hero_id')]['wins']++;
        }
        else {
            $heroes[$slot->get('hero_id')]['loses']++;
        }
    }
}
````
Array $heroes will store wins and loses for each hero.