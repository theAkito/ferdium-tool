# Ferdium Tool

Ferdium tool for yet missing features and bug fixes.

## Usage

Re-order custom workspaces and its services.
```bash
cp ferdium_tool_input/order.yaml.sample ferdium_tool_input/order.yaml
# Edit `ferdium_tool_input/order.yaml` to your desired workspace & service order state.
nu ferdium-ws-order-sqlite.nu
```

## Remarks

Featured in https://github.com/ferdium/ferdium-app/issues/146.

## TODO
- [x] Fix workspace removing most services when running script right after adding a new service <= service likely wasn't added explicitly to this workspace, but only created from within that workspace
- [x] Make `-1` ordinal, so the order in which the YAML array is written takes precedence and one doesn't have to manually re-calculate the ordinals over and over
- [ ] Apply order to "All Services" (no workspace), as well. => `stor import -f server.sqlite | query db $"SELECT * FROM services" | get settings | each { || from json } | select --ignore-errors recipeId isEnabled name order customUrl | sort-by order`
- [ ] Generate configuration YAML from current state of `server.sqlite`

## License
Copyright © 2025  Akito <the@akito.ooo>

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.