I think it is easier to manage things, if we separate ebuilds for installer, client and games and make the latter two meta ebuilds that pull in dependencies and print some user info.

steam-meta pulls steam-client-meta and steam-installer. Games or game engines could get their own meta ebuild and could become dependencies adding use-flags to steam-meta.