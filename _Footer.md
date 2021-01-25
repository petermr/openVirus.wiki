# Manny's Requirements

### 1. Respect quotes while searching terms such as "Essential Oil"

Respecting quotes around multi-word terms (i.e. “Essential Oil” not “essential AND oil”) would increase accuracy thus eliminating thousands of irrelevant hits/downloads and reducing processing time and resources.

### 2. If possible, allow for wildcards within quoted terms so as to allow for capturing terms with and without suffixes. Example "Essential Oil*" to capture Essential Oil or Oils

Assuming this or some other work-around is programatically possible, allowing for wildcards to be used within the quotes surrounding multi-word terms as in this example… 

(“essential oil” OR “essential oils”) (37 characters) vs (“essential oil*”) (18 characters)
… would create the possibility for: 

* Shorter/denser queries, which would allow users to maximize the number of important search terms that could be included (or excluded) within EUPMC’s current 1500 character limit for queries — resulting in more precisely refined resulting downloads for ami to process; and also,
* Clearer, "less fragile” queries would result by the elimination/reduction of opportunities for user entry errors, such as the user getting lost in a sea of brackets and inadvertently missing or mis-placing some, for example.

### 3. Increase query precision with Proximity Operators

Using proximity (near words) operators would allow me to further constrain searches/downloads to only papers that contain say, "Essential Oils" within 5 words (before and/or after) of "Activity" (or better yet, "Activit*" — See requirement #2)

Downloading thousands of irrelevant articles wastes resources: time, energy, disk space, RAM, and processing power Users could devote to other applications. 
The addition of Proximity Query Operators to getpapers — and possibly ami — would drastically reduce such waste as it would allow users to precisely ultra-fine-tune their queries and weed-out extraneous articles. 
And as a result, Users’ — MY — confidence in the results gleaned from the corpus of articles later analyzed by AMI would/could be MUCH greater knowing the corpus extracted by getpapers is be significantly more accurate and precise, and therefore more relevant to me, and hopefully more reliable too; while completely eliminating excess processing time and resources by both getpapers and ami.

#### The “Gold Standard” — Why proximity matters
Generally speaking, my “gold standard” for defining articles of interest — ones worthy of being downloaded and analyzed — are ones that contain one or more sentences that contain three or more key Terms in close proximity to one another, such as the ones in the following example:
“… our objective was to test/measure the (A) anti-microbial [action/effect/effectiveness/capacity] of (B) essential oil (EO) extracted via (B) hydro-distillation from the (C) leaves of (D) North American (E) Thuja Occidentalis (White cedar) against (F) p. acnes, the bacteria associated with (G) Acne Vulgaris appearing on the (H) cutaneous regions of the (I) face, neck and back, of teens who have found other treatments such as (J) [drugs] ineffective.”
Obviously, I have overloaded this sample, but from it, one can plainly see that Proximity Operators using just any three of these key Terms would identify more relevant papers, and thereby generate more relevant results from ami. 

#### The Proximity Operator “Gold Standard” (aka. wishful thinking)
##### Most basic example: 
_**2-Term proximity query**_
`“near((anti-microbial, “p. acnes"), 6)”`

##### Ideal, most flexible/util example: 
_**(n)-Term Proximity query**_ (In this example, n=4)
`“near((“anti-microbial”, “p. acnes”, “essential oil*”)), 6)” `

A working (n)-Term Proximity query such as this would allow the user (i.e. ME) to program getpapers to detect the most predictably useful articles


### 4. Allow users to allocate more RAM to both Getpapers and AMI as available and necessary. 

I've got 32Gigs of Ram I'd like to put to good use. If py doesn't automatically adjust to use RAM intelligently, let's have an option to do that manually please.
