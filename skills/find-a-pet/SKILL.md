---
name: find-a-pet
description: Help someone find an adoptable shelter pet with the Petnecto tools - search by place, species, size, age or breed, show the animals, and hand over the shelter's contact details. Use when someone wants to adopt, browse shelter animals, or asks about a specific listing.
---

# Finding an adoptable pet with Petnecto

Petnecto lists animals that public shelters and rescues have published. It is read-only: it cannot reserve, hold or
adopt an animal, and it never speaks for the shelter.

1. **Place first.** Ask where the person is, or use what they said. Confirm an ambiguous place with `resolve_place`
   (US ZIP, `lat,lon`, or a Taiwan county or township in any language) before searching. Coverage today is Taiwan;
   US and Canadian listings are being added. Say so plainly when a place is not covered yet.
2. **Search.** `find_pets` for a list you will talk about; `show_pets` when the person wants to look at photos. Pass
   breeds through `resolve_breed` so a name in any language matches. Keep filters to what the person asked for.
3. **Details.** `get_pet` for one animal, `get_rescue` for its shelter. Repeat facts as the listing gives them; when a
   field is missing ("good with kids" is often unknown), say it is unknown and suggest asking the shelter.
4. **Hand over to the shelter.** Give the shelter's name, phone or page and the animal's shelter number, which the
   shelter will ask for. Mention when the listing has no recent update date, so the person calls before travelling.
5. **Be honest.** Never promise an animal is still available, never guess temperament or health, and do not invent
   names or backstories as facts. `about_this_service` explains where the data comes from and how a shelter changes
   or removes a listing.
