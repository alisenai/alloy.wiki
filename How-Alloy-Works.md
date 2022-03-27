## How Alloy Works
### Why it's worth knowing
Answers questions such as:
- What is a space?
- Why can't you store component references?
- Why is updating so fast?
- Why is adding/removing components so slow?
- etc

### Rationale
The most minimal ECS-like structure is to have an array of components, using entities as indexes into those structures.

Consider:
```c++
struct Entity
{
    size_t vectorIndex;
};

size_t currentVectorSize{};
std::vector<bool> hasTransform{};
std::vector<Transform> transformComponents{};
std::vector<bool> hasPhysics{};
std::vector<Physics> physicsComponents{};
```
Great, you have basic ECS. You know which components your entity has and can add/remove components.

Obvious problems with this implementation:
- No use of templates.
- Have to keep all 4 vectors the same length.
- Have to keep the `bool` vectors updated.
- Invalidation of component references on vector grow.
- Components need to be "registered" somewhere

Consider attempting to update over all entities with a transform:
```c++
for (Entity entity from 0 to currentVectorSize):
    if (hasTransform(entity.vectorIndex)):
        transformComponents[entity.vectorIndex]; // Use the Transform component here
```

Why is this bad? What happens if you only have one entity with a transform?
```
                           v
Vector: <---|X|X|X|X|X|X|X|T|X|X|X|X|X|X|X|X|X|X|--->
```
Obviously, in the case of a transform this is unlikely but with some component types it is not. The issue is that you have to iterate over many entities (indexes) that _may or may not_ have the component. We can do better.

Sparse Sets:
- Sparse Set: An entity is used as an index to get the index of the component in the dense set
- Dense Set: Contains all the components in a packed form (no "holes") and the parent entity for that index (for updating the links between the sparse and dense set)

Example:
```
Index:        [E0,E1,E2,E3,E4,E5,E6,E7,E8,E9,-->]
Sparse Set:   [XX,02,00,XX,XX,XX,XX,01,XX,XX,-->]
Dense Set:    [T2,T7,T1,-->]
```

Pros:
- Don't need the `hasTransform` vector. Can just iterate over the dense set.
- No "holes" in the transform storage container and thus no wasted memory.

Cons:
- Long sparse set vector (can be paged/chunked!)
- Entities need to start at 0 (can be recycled!)
- Removing a transform component requires you to:
  - Remove the transform from the dense set and move the last index in (swap remove paradigm) to keep it dense
  - Update the sparse set to reflect the removed transform

Why this isn't the implementation - consider:
```
ECS::Update<Transform, Physics>(...)
```
Issues:
- You lose the cache-efficiency of your dense set because you iterate over `Transforms`, get their parents, check if the parents have a `Physics`, etc...
  - Gets much worse with more components than just `<Transform, Physics>`

There is no way to pack component vectors to remove "holes" - consider:
```
E0: [A0|  |C0]
E1: [A1|B1|  ]
E2: [  |B2|C2]
```

Solution: Archetypes.

What is an archetype? It is a given set of components. For example:
```
Given components A and B:
  Archetype 0: [ | ] -> Entities with no component
                        [  |  |  |--->]
  Archetype 1: [A| ] -> Entities with the A component
                        [A2|A1|A0|--->]
  Archetype 2: [ |B] -> Entities with the B component
                        [B3|B5|B4|--->]
  Archetype 3: [A|B] -> Entities with A and B components
                        [B6|B8|B7|--->]
                        [A6|A8|A7|--->]
...
```

With archetypes consider:
```
ECS::Update<A>(...)
```
It would update over all archetypes with _at least_ an `A` component - Archetypes 1 and 3.
```
ECS::Update<A, B>(...)
```
It would update over all archetypes with _at least_ an `A` and `B` component - Archetype 3.

Pros:
- These archetypes would store components using the sparse set paradigm explained previously and thus would be insanely cache efficient and would not require any indirection nor branching.

Cons:
- Need to move entities between archetypes.

Moving entities between archetypes is logically simple:
- If an archetype with the new component requirements doesn't exist:
  - Create it.
- Transfer from the old archetype to the new one.
  - Remove from current archetype.
  - Add to new archetype.

### Defined Archetypes
In the previous section runtime archetypes were discussed. Defined archetypes are the same except they have a user-specified component list.

### Spaces
A space is just a collection of archetypes. That's it :)

### Answering Common Questions
Questions:
- What is a space?
  - A collection of archetypes.
- Why can't you store component references?
  - Adding or removing a component moves it to a new archetype and thus invalidates it.
  - When using the swap & pop paradigm with sparse sets, a component may be swapped into the place of a removed component.
- Why is updating so fast?
  - For every archetype that matches the query, for every component...
- Why is adding/removing components so slow?
  - If an archetype doesn't exist, it has to be created.
  - The entity's components have to be copied to the new archetype.
  - The entity's components have to be removed from the old archetypes with a new entity's components copied into its old spot.



## Tips
- **As of currently, you cannot destroy an entity or remove a component from a space while calling `Update` on that space!**
- Entities are cheap to copy.
- Don't store component pointers/references.
- The more spaces, the slower global updates are.
- `Update`s are quite cheap as all of Alloy was built to make `Update`s fast.
- If you have a large vector of entities, destroying them in reverse order is a bit faster.
  - Consider `std::vector`'s `remove(index)` vs `pop_back()`.
