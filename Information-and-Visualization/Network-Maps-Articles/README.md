# Interactive Network Maps from IPam/Networks/Vlans/Zones

[original community post, Oct 2025](https://community.hudu.com/script-library-awpwerdu/post/interactive-network-maps-from-ipam-networks-vlans-zones-EE1U7wvi0j0uO8Q)

[community post from Mermaid Update, Jul 8 2026](https://community.hudu.com/script-library-awpwerdu/post/feature-spotlight---mermaid-charts-in-hudu-hl70JiMiEesM8H5)

Have you ever wanted to visualize all your networks in Hudu as an interactive network map?
Well, this makes doing so easy, customizable, and effortless! While fairly basic in design, it can make things much easier for our friends to conceptualize a network's topography.

An article is either created or updated with related networks, vlans, zones, addressees, and Domains (shown as **Websites** in some Hudu versions)


### Mermaid Chart Output ***(default)***

<img width="1334" height="998" alt="image" src="https://github.com/user-attachments/assets/dcb2700d-267e-4a82-a582-139d0e948461" />


### SVGHtml Output ***(legacy)***

<img width="3050" height="1246" alt="image" src="https://github.com/user-attachments/assets/24c4f29d-46c4-4b88-9188-32f736bed5e3" />

## Setup
Setup is pretty easy. You have various customization options, but the meat and bones of what is needed is pretty simple and can be found near the top as variables for color. See-also [customizations](https://github.com/Hudu-Technologies-Inc/Community-Scripts/blob/main/Information-and-Visualization/Network-Maps-Articles/README.md#customizations)

## Run Once
To run once or to test it out, you'll want to make sure that your `$HuduBaseURL` is set. Interactive use doesn't need a secrets provider, so you will be asked for your Hudu API key when running in this fashion.

<img width="1098" height="172" alt="image" src="https://github.com/user-attachments/assets/ea9bb684-6816-428d-bec9-33e2e50c1e14" />

## Quick-Start One-liner

Open a new pwsh7 session on your windows device and perform one of the following after replacing 'myurl.huducloud.com' with your hudu url.

### the Ninja-Oneliner [Ninja-Style]

```powershell
$huduBaseurl = "Myurl.huducloud.com"; irm 'https://raw.githubusercontent.com/Hudu-Technologies-Inc/Community-Scripts/refs/heads/main/Information-and-Visualization/Network-Maps-Articles/Network-Maps.ps1' | iex
```

### Clone+Start [Samurai-Style] (requires git scm installed)

```powershell
$huduBaseurl = "Myurl.huducloud.com"; git clone https://github.com/Hudu-Technologies-Inc/Community-Scripts; cd .\Community-Scripts\Information-and-Visualization\Network-Maps-Articles; . .\Network-Maps.ps1;
```

### Download-Extract-Run [Ashigaru-Warrior-Style]

```powershell
$huduBaseurl = "Myurl.huducloud.com"; Invoke-WebRequest https://codeload.github.com/Hudu-Technologies-Inc/Community-Scripts/zip/refs/heads/main -OutFile Community-Scripts.zip; Expand-Archive -Path .\Community-Scripts.zip; cd .\Community-Scripts\Community-Scripts-main\Information-and-Visualization\Network-Maps-Articles; . .\Network-Maps.ps1;
```

## Run on a schedule
If you'd prefer that this runs on a schedule or non-interactively to always give you the most up-to-date network maps, it's recommended that you use an Azure KeyVault for storing your Hudu API key. To enable this, you'll need to make sure $UseAZVault is set to $true, as well as setting your KeyVault name and Hudu API Key secret name. Also, you'll still want to make sure your $HuduBaseURL value is set.

<img width="1090" height="322" alt="image" src="https://github.com/user-attachments/assets/900397e0-0977-4797-8afe-3c7dd3698c9a" />

Each entity in a given network matrix is clickable and drills into the Hudu record for that item.

## Native Mermaid Output

This script now defaults to Hudu's native Mermaid article renderer:

```powershell
$NetworkMapOutputFormat = "Mermaid"
```

In Mermaid mode, the article content is generated as a `<pre class="mermaid">...</pre>` block, so Hudu renders the diagram inside the article after it is saved. The original generated SVG/HTML renderer is still available:

```powershell
$NetworkMapOutputFormat = "SvgHtml"
```

Mermaid output skips the icon upload/bootstrap article because those SVG icon assets are only used by the legacy SVG/HTML renderer. The generated Mermaid diagram still keeps Hudu entity links using Mermaid `click` directives where Hudu's renderer allows them.

The Mermaid renderer reuses the same palette settings where Mermaid supports them:

- `$ColorByType` sets each entity node's fill color.
- `$ColorByStatus` sets a thicker node border for entities with a known status.
- `$CurvyEdges` controls Mermaid's line curve style.
- `$MaxMermaidNodes` caps Mermaid output size. Network, VLAN, zone, and asset backbone nodes are kept; address and Domain nodes are skipped after the cap. Defaults to `250`, and `0` disables the cap.
- `$MaxAddressesPerNetwork` still caps how many IP address records are considered per network before the total Mermaid node cap is applied.

Because Hudu renders Mermaid natively, this mode cannot reproduce the full custom SVG card layout or embedded SVG icons, but the generated article includes a compact legend/header so the diagrams are closer in polish to the original SVG/HTML output.

### Domain (Website) links

The Mermaid renderer can optionally add a **Websites** column in the diagram (Hudu **Domains** related to IP addresses; the script still loads them with `Get-HuduWebsites`):

```powershell
$IncludeWebsiteLinks = $true
$ResolvePublicWebsiteDns = $true
$MaxWebsitesPerAddress = 3
```

Domain links are added when an address FQDN matches a normalized Domain name or host from Hudu for the same company. For public networks (`network_type = 1`), the script can also resolve each Domain’s A records and link Domains whose DNS resolves to the IP address. This intentionally uses DNS rather than WHOIS to keep the map generation fast and avoid loose ownership matches.

### Article Naming and Updates

Network map article names are generated from the prefix, network display name, output suffix, and Hudu network ID:

```powershell
$NetworkArticleNamingPrefix = ""
$NetworkArticleNamingSuffix = "$NetworkMapOutputFormat Chart"
$NetworkArticleIncludeId = $true
```

Including the network ID keeps article names stable and unique even when network names are similar or long. The script also searches for older generated names and an embedded source marker before creating a new article, so reruns should update existing map articles instead of creating duplicates. It does not automatically delete duplicate articles that were already created; those can be reviewed and removed manually after a successful rerun.

Main Entities Mapped:

- VLANs and Zones are in the leftmost two columns (Blue/Orange)
- Networks are in the center column (Green)
- Linked/Associated assets are pulled in (Yellow)
- IP Addresses are rightmost, tied to asset, or directly linked to network (Grey)
- Matched Hudu Domains are shown after IP Addresses when `$IncludeWebsiteLinks` is enabled (Purple)

WAN Networks and Public IP Ranges/Blocks are supported here. Really, anything that is IPV4 is supported!


<img width="2454" height="344" alt="image" src="https://github.com/user-attachments/assets/35ec533b-5b86-48e0-a6cd-a010cb030b13" />

The colors used for both entity types and status indicators can be changed. For example, if you have a lot of asset assignments and you want to see the lines/Bézier curves that are behind entities, you can assign transparency to that object type.

<img width="1760" height="1382" alt="image" src="https://github.com/user-attachments/assets/6ab84bda-d1e3-4a0f-95d3-62756d93bb09" />

## Customizations

### Customization + Options - Info to Display
In addition to customizing colors for certain entity types or status types, there are some items that can be changed to show or not show certain information based on entity type. Generally speaking, there's plenty of room for details, however.

```
$OpenLinksInNewWindow = $false # Open links to assets, networks, vlans, zones, or addresses in new window or same window

$IncludeExtendedNetworkMeta = $true #Show 'Type','LocationId','Description','VLAN ID' in Networks

$IncludeExtendedAssetMeta = $true # Show 'Name','Manufacturer','Model','Serial' Properties in Assets

$IncludeAddressMeta = $true  # Show 'Status','FQDN','Description' properties in Address

$ShowDetails = $true # Add additional relationships and entity details during page generation

$CurvyEdges = $true # Use Bézier curves or straight lines when drawing relationship lines

$SaveHTML=$false # Save a copy of network HTML to local directory
```

### Customization + Options - Palette & Colors
To customize your color palette/scheme, you can simply replace any of the reference colors in this section. Some of these may be subsequently referenced in the $ColorByStatus or $ColorByType lookup tables, just something to take note of.

<img width="638" height="498" alt="image" src="https://github.com/user-attachments/assets/0461c040-cf44-4311-91a8-d67d9b2a4174" />

### Customization + Options - Icons

To change your icon set or to assign other entity types an icon, you can modify this list, below, `$AvailableIcons`. It comes preloaded with some basic icons from [Lucide.dev](https://Lucide.dev) ***(MIT Liscense)***. It's recommended to use SVG data URI for these for more flexible scaling, but you can also use PNG, JPG images if you change the 'type' to the correct extension (omit the dot).

Alternatively, if you have an image/svg as an Upload object in Hudu, you can just set the UploadID to that object's ID, which might be easier.

<img width="1654" height="720" alt="image" src="https://github.com/user-attachments/assets/78078ea9-1ab5-446f-afc1-0905b3a2586b" />

If you want to assign an icon to an entity type that doesn't currently have one, like $Address in above example, you can simply follow the same convention in $IconByType, above, and ensure the Name matches the icon already in Hudu or to-be-updated. To remove an icon from an entity type, you can set it to $null in the $IconByType array. Icons in this table are looked up in Hudu, so whether you specify existing uploaded images or new ones with data in Icon= section, they are only uploaded one time.

### Customization + Options - Alternative Status/Role Naming Conventions

If you are using alternative list item names for your Network Roles or your Network/Address Statuses, you can simply update the name of each status type here (left-side in below example)
You can reference a color from the colors definitions or just define a hexadecimal color directly.

<img width="762" height="428" alt="image" src="https://github.com/user-attachments/assets/052d8522-19a6-471c-9b80-cb553cbc99ba" />

You can also change the card color for each individual entity in the same way, in this other map/hashtable, $ColorByType.

<img width="614" height="328" alt="image" src="https://github.com/user-attachments/assets/db67dfe7-5b79-40fa-b654-d29a463ed7dd" />


## History

July 8, 2026 - Added support for Mermaid Charts on network maps. Also added Domain linking for public-facing IP addresses that match a Domain in the same company.
