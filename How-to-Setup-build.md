All my tasks are currently delivered to the marketplace using the Package and Publish tasks from this extension. Setting up a build definition for your task is straightforward:

## 1. Create a new build definition

Go to the Build tab of your Project and add a new Build Definition. (You cannot use a XAML Build). I use the Empty template to start from. Set the following settings to get started:

 * **Variables** - Create a new variable called `CreateExtension.OutputPath` to capture the generated extension. You do not need to enter a value.
 * **General** - Set the build number format to `1.0.$(Build.BuildId)` if you want to setup automated versioning.

## 2. Add the task to your workflow

Click the *Add build step...* button on your newly created build definition and find the **Package and Publish VSTS Extension** from the **Package** category.

Fill in the following fields:

 * **Publisher ID** - Your Publisher ID
 * **Extension ID** - Your Extension ID
 * **Extension Tag** - (Optional) I use tags to differentiate between my own Development version `DEV`, a private preview `TEST` version and the current stable version `{EMPTY}` on the marketplace. 

In the **Override - Version** section optionally select the following options

 * **Override Extension Version**
 * **Version** - `$(Build.BuildNumber)` to use the build number setup in step 1.
 * **Override Visibility** - `Private` to make sure that the generated package is not visible on the marketplace while you're testing.

If your build agent doesn't have `tfx` installed (or if you're using the Hosted agent), then go to the Global section and select:
 * [x] **Install Tfx**
 * **Tfx Location** - (Optional) You can specify where tfx will be installed. If you leave this field empty then tfx will be installed in a subfolder of the `agent\tasks\{task}\tools` folder. A good alternative would be `$(Agent.WorkFolder)\Tools`.

## 3. Add a Copy and Publish Build Artifacts task

Click the *Add build step...* button again and add one **Copy and Publish Build Artifacts** task and one **Publish Build artifacts** task. The first one we'll use to create an artifact from the sources, the second one to capture the generated vsix.

Select the added **Copy and Publish Build Artifacts** task in your workflow and set the following parameters:

 * **Copy Root** - `$(Build.SourcesDirectory)`
 * **Contents** - `**\*`
 * **Artifact Name** - "src"
 * **Artifact Type** - "server"

Select the added **Publish Build Artifact** task in your workflow and set the following parameters:

 * **Path to Publish** - `$(CreateExtension.OutputPath)`
 * **Artifact Name** - "vsix"
 * **Artifact Type** - "server"

## 4. Test your build to see that it generates the vsix and creates the expected artifacts. 

Look at the build artifacts to see that it generates the correct vsix file. Optionally upload it to the generated vsix to the marketplace.

## 5. Enable publishing

Now that you've inspected the generated vsix and found it to your liking, you can setup automatic publishing. In this step we'll assume that you'll publish to your `DEV` extension-id using Continuous Integration.

Select the **Package and Publish VSTS Extension** and enable

 * [x] **Enable Publishing**
 * [x] **Advanced \ Preview**

Run a new build and inspect the warning that's generated because Preview Mode is still enabled. 

If you don't see anything weird you're almost set to publish to the marketplace. First [setup your marketplace endpoint](https://github.com/jessehouwing/vsts-extension-tasks/wiki/How-to-Setup-Marketplace-Endpoint). Then turn off Preview and you're done!

 * [x] **Enable Publishing**
 * [ ] **Advanced \ Preview**

Queue a build and the resulting vsix should automatically be published to the marketplace.

### Next steps

The next step would be to setup Continuous Delivery by testing the extension works on your dev account and then pushing it along a release pipeline to a private test audience and finally all the way to the public marketplace. Unfortunately this is currently not possible using only the generated VSIX, so you'll have to keep generating new VSIXs from the sources published.

To setup CD you have two options, one is to setup Release Manager, the other is to use a second Build Definition. The former works great when you're using a single branch strategy. The latter works great when using something like GitFlow to manage your sources.