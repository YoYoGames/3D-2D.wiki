## Main Pane

### Model Tab

![Model_Tab](/images/Model_Tab.png)

1. Here you can switch between `Model` and `Attachments` tabs. Under `Model` you can find configuration of the main model. Attachments are secondary models, available only when the main one is imported.
2. Here you can select path to the main model and import it using the `Import` button.
3. These inputs control the main model’s position, rotation and scale.
4. Using these two buttons you can flip the main model’s texture coordinates horizontally and vertically if required.
5. Here you can find and switch between all animations that the main model has.
6. Here you can find all materials that the main model has. When you put mouse cursor over a material, parts of the model that use the material will be highlighted with a purple border (in the [Viewport](Viewport.md)). When you click on a material sphere, you can select a texture that the material uses. A loaded texture can be removed using the little cross button. Additionally you can also change the material color after clicking the color box below the material sphere.
7. Here you can enable/disable and configure the color of the ambient light.
8. Here you can configure directional lights. The `Enabled` checkbox enables/disabled all added directional lights. Using the `Add` button you can add more directional lights. Maximum is 8. Each directional light has its own direction and color and can be enabled disabled using the eye icon button. You can use the trash can icon button to delete a directional light.

### Attachments Tab

![Attachments_Tab](/images/Attachments_Tab.png)

1. Here you can switch between `Model` and `Attachments` tabs.
2. Here you can use the `Add Attachment` button to add a new attachment to the main model. Below there is a list of all added attachments. When you click an attachment in the list, it becomes selected and you can configure its settings.
3. Using this input you can load an attachment model. The rest of the attachment’s settings are not visible until its model is loaded.
4. Using this input you can change the name of the attachment.
5. If the main model is animated, you can select this dropdown to attach the attachment to a specific bone of the main model and its position and rotation becomes relative to the bone.
6. Here you can configure the attachment’s transformation: its position, rotation and scale relative to the bone that it is attached to.
7. Using these two buttons you can flip the attachment’s texture coordinates horizontally and vertically if required.
8. Here you can find all the materials that the attachment has and you can configure the same way as you would for the main model.
9. Using this button you can delete the selected attachment.