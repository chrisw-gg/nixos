
This repository contains a nixos configuration for my home PC 'starfield'.

# How to use

This setup requires you to have a flake.nix file in your /etc/nixos directory which will point to this repository.

Example file:

```
{
  description = "Nixos config flake";

  inputs = {
    mydesktops.url = "github:chrisw-gg/nixos";
  };

  outputs = { self, mydesktops }@inputs:
    let mydesktop = import mydesktops;
    in {
      nixosConfigurations = mydesktop.outputs( {self=self; } );
    };
}
```

After pushing changes to this repository, you can then apply those changes by running the following commands:

```
cd /etc/nixos

# Update flake.lock
sudo nix flake update

# Apply the updates
sudo nixos-rebuild switch --flake .#starfield
```
