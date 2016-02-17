Let's say we have an User Model, and a List of Friends, and once that we add a new user to the system, update our friends list. 

We'll have a service that will receive the new user information (let's say from GCM):

```java
@EService
public class GcmIntentService extends IntentService {
    @Override
	protected void onHandleIntent(Intent intent) {
	    Bundle extras = intent.getExtras();
	    GoogleCloudMessaging gcm = GoogleCloudMessaging.getInstance(this);
		String messageType = gcm.getMessageType(intent);

		if (!extras.isEmpty()) // has effect of unparcelling Bundle
			if (GoogleCloudMessaging.MESSAGE_TYPE_MESSAGE.equals(messageType)) {

				try {
					if (extras.containsKey("Object")) {
						String event = extras.getString("Object");
						Gson gson = new Gson();
						GCMEvent gcmEvent = gson.fromJson(event, GCMEvent.class);

                        switch (gcmEvent.getType()) {
                            case new_notification:
                            case notification:
                                Notification_ notification = new Gson().fromJson(gcmEvent.getObject(), Notification_.class);
                                notification.save();

                                UpdateUIEvent_.post();

                                if (notification.getToUser().equals(user.getRemoteId()) &&
                                    gcmEvent.getType().equals(GCMEvent.Types.new_notification)) {
                                    pushNotify(notification);
                                }

                                break;

                            case user:
                                User_ user = new Gson().fromJson(gcmEvent.getObject(), User_.class);

                                new Delete().from(User_.class).execute();
                                new Delete().from(Partner_.class).execute();
                                new Delete().from(Address_.class).execute();
                                user.putModel_("", "");

                                UpdateUIEvent_.post();
                        }


}
```