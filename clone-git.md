Adempiere has 42 nested (eclipse) projects (==Subdirs in git).

You can 
- [Checkout adempiere from Git](https://klst.gitbook.io/adempiere/dev/eclipse#adempiere-in-eclipse) from the eclipse Welcome page
- or via Import Projects from Git

![grafik](https://user-images.githubusercontent.com/3493126/216815531-d91c27e9-1200-4d3c-9fb9-e10880cee2d6.png)

# Cloning ...

It takes a while.
Meanwhile you can think about the differce between "nested (eclipse) projects", "Subdirs in git" and "git Submodules".

![grafik](https://user-images.githubusercontent.com/3493126/216849265-aef47f00-d220-4589-9043-bccbf0d7138e.png)

- Import existing Eclipse projects
- but unselect the root project "adempiere"

![grafik](https://user-images.githubusercontent.com/3493126/216849418-2ea52ce8-d3e4-43f3-95ad-812fd9c196e5.png)

There are two ways eclipse shows you a big project with nested subprojects. As one big project. Or as 42 (nested) projects. I prefere the second.

# Build Path Problems

When cloning and checkout is finished you will see a missing extension window (ignore it for now) and some Problems you should not ignore:

![grafik](images/AD394-IDE-eclispse.PNG)

![grafik](https://user-images.githubusercontent.com/3493126/216816632-42dd278f-e350-4134-83a0-88380dd9d55c.png)

## Why

In ADempiere there are 3 different build methods
- ant
- gradle - introduced with V3.9.4
- the default eclipse jdt javabuilder - defined but not used and not maintained by the AD-developers. This is why we get the Problems.

## What to do

### Resolve the cycles

What are project cycles?

example:
```
Description	Resource	Path	Location	Type
One or more cycles were detected in the build path of project 'base'. The paths towards the cycle and cycle are:
->{base, org.adempiere.project}
->{base, org.adempiere.project, org.adempiere.request}
base->{org.adempiere.project, org.adempiere.request}
->{base, org.adempiere.request}	base		Build path	Build Path Problem
```

This was discussed in [issue 2231](https://github.com/adempiere/adempiere/issues/2231) and [pull 2400](https://github.com/adempiere/adempiere/pull/2400).

### missing libraries and other Problems

You can solve each problem step by step or you can clone the branch `3.9.4.-de-1` from `git@github.com:homebeaver/de-mpiere.git`

