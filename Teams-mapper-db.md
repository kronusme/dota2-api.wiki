Simple demo for mapping matches from local DB using team_id criteria:
```php
<?php
require_once('config.php');
$team_id = 22906; // Team we want to display
$db = db::obtain();
$matches_mapper_db = new matches_mapper_db();
$results = $matches_mapper_db->set_team_id($team_id)->load();
foreach($results as $match) {
    echo '<p>'.$match->get('radiant_name').' - '.$match->get('dire_name').'
            <br />Duration: '.date('i:s', $match->get('duration')).'
            <br />Date: '.$match->get('start_time').'
            <br />First blood: '.date('i:s', $match->get('first_blood_time')).'
          </p>';
}
```