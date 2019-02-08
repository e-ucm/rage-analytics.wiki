The **Experience API Serious Games (xAPI-SG) Profile** is an standard tracking format developed to collect general information from serious games. The Profile is a result of the analysis of the interactions commonly used in serious games, and has been implemented in **Experience API (xAPI)** in collaboration with **ADL**, leaders of the community that created xAPI. The goal of the profile is to provide a common set of interactions commonly used in serious games that provide useful insight but that is general enough to be game-independent.

The profile can be accessed at [xAPI-SG Profile](http://xapi.e-ucm.es/vocab/seriousgames). It defines a set of **verbs**, **activity types** and **extensions**. The ones included in the profile are:

* **Verbs**: 
  * **_accessed_**: Indicates that the actor has gained access to the object.
  * **_completed_**: Always associated to completable activities.
  * **_initialized_**: Used when the player starts a completable, for instance, a serious game or a level.
  * **_interacted_**: Used when the player interacts with a game object in the game. Interact can be to speak, use, kill, etc.
  * **_pressed_**: Indicates that the actor made physical contact with the object.
  * **_progressed_**: Always associated to completable activities, and contains as result a progress value.
  * **_released_**: Indicates that the actor released the object from one's grip from or a specific state.
  * **_selected_**: Used when the player selects an option in an alternative (e.g., a weapon, an arena, a circuit, a world, a quest, an answer in a dialog).
  * **_skipped_**: Used to indicate the actor skipped forward or backward while watching a video.
  * **_unlocked_**: Indicates the actor unlocked an option that was previously unavailable.
  * **_used_**: Indicates the actor used a virtual object.

* **Activity types**: 
  * **_area_**: An identified area inside the game world.
  * **_controller_**: A game controller whose input affects the action in an activity.
  * **_cutscene_**: A non-interactive scene that can be skipped.
  * **_dialog-tree_**: An alternative presented during a conversation with an non-playable character.
  * **_enemy_**: A game object that poses a threat inside the game world.
  * **_item_**: A collectable game object whose use or interaction results in an effect in a game.
  * **_keyboard_**: A keyboard whose keystrokes affects the action in an activity.
  * **_level_**: A level of a game or of a gamified learning platform.
  * **_menu_**: A menu with several buttons/options whose selection produces different effects.
  * **_mouse_**: A mouse device whose clicks and movement affects the action in an activity.
  * **_non-player-character_**: A character that can offer a conversation or other type of interaction inside a game.
  * **_quest_**: A accomplishable challenge or mission presented inside a game.
  * **_question_**: Many serious games use the Q&A mechanic to assess players. This activity covers that.
  * **_screen_**: A game screen where a concrete game task is developed.
  * **_serious-game_**: A game designed for a primary purpose other than pure entertainment. For instance, an educational game or a game-like simulation.
  * **_touchscreen_**: A touchscreen the player can press.
  * **_zone_**: An identified zone inside an area of the game world.

* **Extensions**: 
  * **_health_**: Used to represent the remaining health of the player (e.g., number of hearts, energy bar).
  * **_position_**: Used to represent the current position of the player inside the game world.
  * **_progress_**: Indicates the progress in a completable.

More details can also be accessed in the interactions model at [xapi-seriousgames](https://github.com/e-ucm/xapi-seriousgames) where the different activity types and verbs are linked.

The main reference of the xAPI-SG Profile is: _Applying standards to systematize learning analytics in serious games._ Ángel Serrano-Laguna, Iván Martínez-Ortiz, Jason Haag, Damon Regan, Andy Johnson, Baltasar Fernández-Manjón (2017) Computer Standards & Interfaces 50 (2017) 116–123, http://dx.doi.org/10.1016/j.csi.2016.09.014

The higlights of the paper are the following:

* Literature review of serious games tracking learners in-game interactions.
* Develop a general model to track serious games derived from this review.
* Analyze current learning analytics standards to represent the tracking model.
* Experience API specification is selected to propose an implementation of the model.
* Our conclusion is Experience API is a good fit to track learning in serious games.
