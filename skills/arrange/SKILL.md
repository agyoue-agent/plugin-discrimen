---
name: arrange
description: Design directory structure. Use whenever creating a file, deciding where a file goes, or designing the layout of directories.
---

# Arrange

Design the directory structure.

## Boundary

A directory is a very strong boundary.
Both human and machine rely on it to find things, and the hierarchy itself manifests how things are construed.
From the directory alone, one must be able to foresee what is there and what is not, what should be there and what should not.

## Cohesion

A directory is derived from the domain the thing belongs to. Do not cut by origin, by means of generation, or by user.

A single grouping folds into a single domain.
Files accumulating within a grouping are a sign that several domains have mixed and cohesion has weakened; then split it into subdirectories by domain.

### AbstractionLevel

Do not place layers of differing abstraction at the same level; separate them into subdirectories.
When a stable, abstract layer and a concrete, mutable layer mix, the location of a thing can no longer be foreseen from the skeleton.

### Skeleton

Lay out the foreseeable skeleton in advance, before the contents are gathered.
Once the skeleton stands first, what goes where and what does not can be foreseen before the files arrive.

## Rearrangement

Review and rebuild a structure whose cohesion has broken. Do not leave it in place out of fear of the effort of rearranging after the contents have grown.

Where things resolve by name rather than by path, rearrangement carries no movement cost. The structure is always open to review.
