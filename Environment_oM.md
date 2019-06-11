# Welcome to the Environment object model (Environment_oM)

The Environment_oM provides a range of objects for Building Environment engineers, including MEP, Sustainability, and Building Physics disciplines. The objects are designed to provide a BHoM standard for describing the objects relevant to the Building Environments discipline.

Our objects are divided into two main categories, geometrical and analytical. Geometrical objects are parts of our discipline which have geometrical representations - these might be walls with the outlines, windows with frames, or entire buildings. Analytical objects are objects which are necessary to the analysis we perform, but do not contain their own geometrical representation*

*This may change - for example at the time of writing, a `Space` object does not have any geometrical representation at this time, but we will likely bring in 3D meshing for describing the volumes of spaces in the future