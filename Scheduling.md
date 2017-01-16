## Scheduling
This is an instrument that sees the grain as an entity that can be created and destroyed. The grain has a certain lifetime and it doesn't exist outside of this lifetime. This approach allows great freedom in the temporal position of grains opposed to approaches where the synthesis is implemented by overlaying two windowed audio loops. Because I chose this approach we have to devise a way for the grain to start and to end.

For this we must implement three things:
1. The `Grain` class will be extended by a `onset` and a `length` member. The onset member will define the time at which the grain becomes 'active' and will be processed. The `length` member will define the length the grain will be playing and, if the position surpasses the length value, deleted.
2. The grains will be organized in a collection.
3. We will define a scheduling function which will run on a background thread of the `AudioProcessor` object. This function will create `Grain` objects in timed intervals which we should be able to control. The `Grain` objects should be created with all the necessary values. The function will also delete all the grains that are no longer being played.

Let's start by extending the grain class.

[<<< last Chapter](https://github.com/passivist/GRNLR/wiki/First-Button)
[next Chapter >>>](https://github.com/passivist/GRNLR/wiki/Make-Grains-End)
