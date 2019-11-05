There are multiple  OOB generic methods to work with objects: `Create`, `Edit`, `Delete`, `Select`, `Release` and etc. But Orienteer has possibility to create custom methods for documents/objects of a specific class. For example, you can have button `Invite` on entity UserInvitation or `Run` on IntegrationConfiguration and etc.

There are 2 ways to do that:

# Defining your own IMethod

You can define your own class IMethod:
```java
@OMethod(
        titleKey = "command.crm.new.contact",
        icon = FAIconType.plus,
        bootstrap = BootstrapType.PRIMARY,
        order = 20,
        filters = {
                @OFilter(fClass = ODocumentFilter.class, fData = OfferAIUserContact.CLASS_NAME),
                @OFilter(fClass = PlaceFilter.class, fData = "STRUCTURE_TABLE"),
                @OFilter(fClass = OrienteerUIFilter.class, fData = "ORIENTEER"),
                @OFilter(fClass = ORoleFilter.class, fData = OfferAIUsersModule.ROLE_BUYER_AGENT),
        }
)
public class NewContactMethod extends AbstractOMethod {
    @Override
    public Command<?> createCommand(String id) {
        return new AjaxFormCommand<Object>(id, getTitleModel()) {

            @Override
            protected void onInstantiation() {
                super.onInstantiation();
                applyVisualSettings(this);
            }

            @Override
            public void onSubmit(AjaxRequestTarget target) {
                throw new RedirectToUrlException("/browse/" + OfferAIUserContact.CLASS_NAME);
            }
        };
    }
}

``` 