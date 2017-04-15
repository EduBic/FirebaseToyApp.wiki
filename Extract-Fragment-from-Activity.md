### Overview
We will see how to extract UI elements and operation from activity and put them into a fragment. In this way we obtain a more clean activity.

## Start
We start with this activity:

```java
public class MainActivity extends AppCompatActivity implements IRepository.RepositoryListener {

    public static final int RC_SIGN_IN = 1;
    private static final int RC_PHOTO_PICKER = 2;

    private ListView mMessageListView;
    private MessageAdapter mMessageAdapter;
    private ProgressBar mProgressBar;
    private ImageButton mPhotoPickerButton;
    private EditText mMessageEditText;
    private Button mSendButton;

    private IRepository mRepository;

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // init Repository
        mRepository = new Repository();
        mRepository.setViewListener(this);

        // Initialize references to views
        mProgressBar = (ProgressBar) findViewById(R.id.progressBar);
        mMessageListView = (ListView) findViewById(R.id.messageListView);
        mPhotoPickerButton = (ImageButton) findViewById(R.id.photoPickerButton);
        mMessageEditText = (EditText) findViewById(R.id.messageEditText);
        mSendButton = (Button) findViewById(R.id.sendButton);

        // Initialize message ListView and its adapter
        List<FriendlyMessage> friendlyMessages = new ArrayList<>();
        mMessageAdapter = new MessageAdapter(this, R.layout.item_message, friendlyMessages);
        mMessageListView.setAdapter(mMessageAdapter);

        // Initialize progress bar
        mProgressBar.setVisibility(ProgressBar.INVISIBLE);

		/* set listeners for UI elements */
    }
	
    protected void onPause() {
        super.onPause();
        mRepository.detachAuthStateListener();
        mMessageAdapter.clear();
    }

    protected void onResume() {
        super.onResume();
        mRepository.attachAuthStateListener();
    }

    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        if (requestCode == RC_SIGN_IN) {
            if (resultCode == RESULT_OK) {
                Toast.makeText(this, "Signed in", Toast.LENGTH_SHORT).show();
            } else if (resultCode == RESULT_CANCELED) {
                Toast.makeText(this, "Signed in cancel", Toast.LENGTH_SHORT).show();
                finish();
            }
        }
        else if (requestCode == RC_PHOTO_PICKER && resultCode == RESULT_OK) {
            Uri selectImageUrl = data.getData();
            mRepository.pushImage(selectImageUrl);
        }
    }
	
	/*
		Other code for management menu and
		Overrides of IRepository.RepositoryListener 
	*/
}
```

We need to extract:
1. fields of Ui elements;
2. repository reference;
3. the MessageAdapter;
4. the initialization of them and the listeners attach to them (comment part);
5. code for management menu
5. onActivityResult()
6. the implementation of IRepository.RepositoryListener interface


### The Fragment

Create a new class that extends android.support.v4.App.Fragment:

´´´java

public class ChatFragment extends Fragment {

	public ChatFragment() { }

    public static ChatFragment newInstance() {
        return new ChatFragment();
    }
}

```

### Extract Fields

Now we copy and paste the fields of UI from MainActivity to ChatFragment

´´´java

    private ListView mMessageListView;
    private ProgressBar mProgressBar;
    private ImageButton mPhotoPickerButton;
    private EditText mMessageEditText;
    private Button mSendButton;

```

ok, now it's the turn of the repository reference, we add also the setRepository() for inject it from an external class:

´´´java

    private IRepository mRepository;
	
	public void setRepository(@NonNull IRepository repo) {
        this.mRepository = repo;
    }

```

then we do the same thing with the Adapter:

´´´java

    private MessageAdapter mMessageAdapter;

```

Now we can update the code into the methods of Fragment:

´´´java
	
	@Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        List<FriendlyMessage> friendlyMessages = new ArrayList<>();
        Context context = getActivity().getApplicationContext();
        mMessageAdapter = new MessageAdapter(context, R.layout.item_message, friendlyMessages);
    }
	
	@Override
    public void onPause() {
        super.onPause();
        mRepository.detachAuthStateListener();
        mMessageAdapter.clear();
    }

    @Override
    public void onResume() {
        super.onResume();
        mRepository.attachAuthStateListener();
    }

```

**N.B.** We need to have into MessageAdapter getView method the following code:

´´´java
LayoutInflater inflater = LayoutInflater.from(parent.getContext());
convertView = inflater.inflate(R.layout.item_message, parent, false)
```

### The View into the Fragment

We can create the View of Fragment but first we create chat_frag layout (copy and paste from main_activity layout) and update the xml for the activity. main.activity.xml becomes:

´´´xml

<?xml version="1.0" encoding="utf-8"?>
<FrameLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        android:id="@+id/content_frag"
        android:layout_width="match_parent"
android:layout_height="match_parent" />

```

In ChatFragment override the onCreateView() method and put into all the code for init UI that it is into onCreate() of MainActivity (also the listeners attach to UI elements):

´´´java

@Nullable
    @Override
    public View onCreateView(LayoutInflater inflater, @Nullable ViewGroup container, Bundle savedInstanceState) {

        View root = inflater.inflate(R.layout.chat_frag, container, false);

        mProgressBar = (ProgressBar) root.findViewById(R.id.progressBar);
        mMessageListView = (ListView) root.findViewById(R.id.messageListView);
        mPhotoPickerButton = (ImageButton) root.findViewById(R.id.photoPickerButton);
        mMessageEditText = (EditText) root.findViewById(R.id.messageEditText);
        mSendButton = (Button) root.findViewById(R.id.sendButton);

        mMessageListView.setAdapter(mMessageAdapter);

        mProgressBar.setVisibility(ProgressBar.INVISIBLE);

        mPhotoPickerButton.setOnClickListener(new View.OnClickListener() {
            @Override public void onClick(View view) {
                Intent intent = new Intent(Intent.ACTION_GET_CONTENT);
                intent.setType("image/jpeg");
                intent.putExtra(Intent.EXTRA_LOCAL_ONLY, true);
                startActivityForResult(
                        Intent.createChooser(intent, "Complete action using"),
                        RC_PHOTO_PICKER);
            }
        });

        mMessageEditText.addTextChangedListener(new TextWatcher() {
            public void beforeTextChanged(CharSequence charSequence, int i, int i1, int i2) { }

            public void onTextChanged(CharSequence charSequence, int i, int i1, int i2) {
                if (charSequence.toString().trim().length() > 0) {
                    mSendButton.setEnabled(true);
                } else {
                    mSendButton.setEnabled(false);
                }
            }

            public void afterTextChanged(Editable editable) { }
        });
        mMessageEditText.setFilters(new InputFilter[]{new InputFilter.LengthFilter(Repository.DEFAULT_MSG_LENGTH_LIMIT)});

        mSendButton.setOnClickListener(new View.OnClickListener() {
            @Override public void onClick(View view) {
                String textMsg = mMessageEditText.getText().toString();
                mRepository.pushMessage(textMsg);
                mMessageEditText.setText("");
            }
        });

		// for the menu, we will see it later
        setHasOptionsMenu(true);

        return root;
    }

```

Override onActivityResult and copy static fields from MainActivity (replece "this" into the method with getActivity, and "MainActivity." for static field):

´´´java

	public static final int RC_SIGN_IN = 1;
    private static final int RC_PHOTO_PICKER = 2;

	@Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        if (requestCode == RC_SIGN_IN) {
            if (resultCode == MainActivity.RESULT_OK) {
                Toast.makeText(getActivity(), "Signed in", Toast.LENGTH_SHORT).show();
            } else if (resultCode == MainActivity.RESULT_CANCELED) {
                Toast.makeText(getActivity(), "Signed in cancel", Toast.LENGTH_SHORT).show();
                getActivity().finish();
            }
        }
        else if (requestCode == RC_PHOTO_PICKER && resultCode == MainActivity.RESULT_OK) {
            Uri selectImageUrl = data.getData();
            mRepository.pushImage(selectImageUrl);
        }
    }
	
```


### Extract the menu

´´´java

	@Override
    public void onCreateOptionsMenu(Menu menu, MenuInflater inflater) {
        inflater.inflate(R.menu.main_menu, menu);
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.sign_out_menu:
                // sign out for firebase authentication
                AuthUI.getInstance().signOut(getActivity());
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }

```

Finally implements the RepositoryListener interface:

´´´java
	// Callbacks from Repository
    @Override
    public void clearAllMessage() {
        mMessageAdapter.clear();
    }

    @Override
    public void newMessage(FriendlyMessage msg) {
        mMessageAdapter.add(msg);
    }

    @Override
    public void notifyUser(String msg) {
        Toast.makeText(getActivity(), msg, Toast.LENGTH_SHORT).show();
    }

    @Override
    public void requestAuthentication() {
        startActivityForResult(
                AuthUI.getInstance()
                        .createSignInIntentBuilder()
                        .setIsSmartLockEnabled(false)
                        .setProviders(
                                AuthUI.EMAIL_PROVIDER,
                                AuthUI.GOOGLE_PROVIDER)
                        .build(),
                RC_SIGN_IN);
    }

    @Override
    public void updateMsgLength(int length) {
        mMessageEditText.setFilters(new InputFilter[] { new InputFilter.LengthFilter(length)});
    }
```


### Finish

Finally let's see the MainActivity without all the extracted code:

´´´java
public class MainActivity extends AppCompatActivity {

    private IRepository mRepository;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

		// THE NEW PART: management of Fragment
        ChatFragment chatFragment =
                (ChatFragment) getSupportFragmentManager().findFragmentById(R.id.content_frag);

        if (chatFragment == null) {
            chatFragment = ChatFragment.newInstance();
            FragmentTransaction transaction = getSupportFragmentManager().beginTransaction();
            transaction.add(R.id.content_frag, chatFragment);
            transaction.commit();
        }

        // init Repository
        mRepository = new Repository();
        mRepository.setViewListener(chatFragment);
        chatFragment.setRepository(mRepository);
    }
}
```