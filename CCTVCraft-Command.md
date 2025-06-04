# Overview
The CCTVCraft command is a command anyone can use. This command has only commands not designed for cheating, while still allowing some advanced features to be used, such as listing member names of permissions for blocks the player owns.

# Structure
- ``cctvcraft`` The root command.
  - ``members`` - The root command for managing permission-based systems.
    - ``add`` - The root command for adding new members to your default members list.
      - ``playerName`` - The display name of the member you wish to grant permission to.
    - ``clear`` - A command that clears your default members list.
    - ``help`` - Gives some information about the member's system.
    - ``list`` - A root command for listing members.
      - ``default`` - Selects the default members list for your player.
        - ``page`` - The page number to display, index starts with page 0.
      - ``position`` - Selects the block's position to list members from.
        - ``page`` - The page number to display, index starts with page 0.
    - ``remove`` - A root command for removing members from your default members list.
      - ``playerName`` - The display name of the member you wish to revoke permission to.
  - ``wiki`` - Gives a link that can open directly to this wiki.