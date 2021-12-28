# Overview
A HotWorld objects represents the HotBlocks monitor for a specific world. You enable a world for HotBlocks by createing the apropriate HotWorld object (via the _addHotWorld_ API-function). The deactivation is done by _removeHotWorld_. If you need an existing HotWorld object for a specific word, just call  _findHotWorld_ (see [[WorldManager]]).

# Public functions
### isPause
    public boolean isPause()
Get the current pause state of the world. In pause, player movements don't trigger a check. Existing modifications still contiune running.

### setPause
    public void setPause(boolean pause)
Set the pause mode.

### getScoredPlayers()
    public List<UUID> getScoredPlayers()
If you define a _point_ property in the [[Rules]] configuration, the player is awarded with points if he triggers a modification. The points are counted 
internally. With this function you can get a list of players wich have received points in the current world. You can get the Name of the player by calling `Bukkit.findOfflinePlayer(UUID).getName()`.

### getPlayerScore
    public int getPlayerScore(UUID playerUUID)
Get the current player score in this world. If the player was not found or has not achieved any points, zero is returned.



	public Objective getObjective() {
	public void setObjective(Objective objective) {
	public World getWorld() {
	public EventHelper getEventHelper() {
	public ConfigRule findDefaultRule(Player player, Coordinate blockCoordinate) {
	public ConfigRule findRule(Player player, Coordinate blockCoordinate) {
	public Modification generateDefaultModification(Coordinate blockCoordinate, ConfigRule rule) {
	public Modification generateModification(Player player, Coordinate blockCoordinate, ConfigRule rule) {
	public boolean triggerBlock(Player player, Coordinate blockCoordinate, ConfigRule rule) {
	public boolean checkBlock(Player player, Coordinate blockCoordinate) {
	public int checkPlayer(Player player, Location targetLocation) {
	public int checkWorld() {
	protected void cancel() {

