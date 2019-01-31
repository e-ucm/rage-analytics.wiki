# Beaconing Bundle Combines 3 different Analysis


This is a bundle of three other mayor analysis described below: GLP Analysis, Performance Analysis and Overall Analysis.

The Beaconing Bundle Analysis in combination with the Default Analysis will provide the full functionality of the Rage-Analytics Realtime module

## GLP Analysis

GLP Analysis takes care of the Analytics tree, managing the control of the traces that should be bubbled upwards the tree (from leafs to parents until they reach the root level) and some functionality additional related with completing leafs and progressing the parent nodes accordingly. The GLP Analysis performs the following analysis:

1. Bubble traces upwards to the parent. When a trace is bubbles the fields _originalId_(the ID of the node where the first bubbling process started) and _childId_(the ID previous node that the trace came from) are set.
2. Each time a node is COMPLETED, the parent node (if available) will progress accordingly (proportionally to the total nodes that have been completed divided by the total children count). When all the children of a node are completed, the node progresses to 100% and completes itself as well.
3. Each time a COMPLETED trace with success = true is received on a leaf, the analysis checks whether the score of the trace full fills the "partialThreshold" requirements of the attached node in the tree. If it is fulfilled, then the "contributes" (with "competencies" and "learningObjectives") is added to the given player in the given node in the index "results-nodeId" and the global value is computed in the "results-rootId" as well.