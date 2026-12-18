# 508: Do Not Comment Inside a Method

Write no comment inside a method of Java or JavaScript code, in production code and in tests: neither a label above a block (`// Resources`, `// Inactive object definition`) nor a sentence that tells what the next statements do. Let the names of the methods, the helpers, and the variables tell the story, and put the reason for the change in the commit message. Playwright tests are the exception: a comment that names a step of the user flow stays there, and rule 205 sorts those blocks.

Keep a comment only when it gives a reason that the code cannot show, such as the behavior of a framework, a transaction boundary, or a race, so that a reader does not undo the code that depends on it.

**Rationale:** A label or a narrating comment repeats what the code already says, and it goes stale when the code changes, because nothing compiles or runs it. Methods without such comments read the same way everywhere, and nobody has to judge which comment earns its place.

A violation is a line or block comment that the change adds inside a method or a function of a Java or JavaScript file (`*.java`, `*.js`, `*.jsx`, `*.ts`, `*.tsx`) when the comment labels a block or describes what the code does. Do not flag a comment that the change does not add or edit, a comment in a Playwright test under `modules/test/playwright`, a comment that gives a reason the code cannot show, a label that the change adds among sibling blocks that already have labels (rule 001), a directive for a tool such as `// @ts-ignore` or `// eslint-disable-next-line`, or a license header, a Javadoc, or a JSDoc.

**Example:** Brian Chan removed the labels `// Segments experience` and `// Resources` from `SegmentsExperienceLocalServiceImpl` in commit `f058f50fdcd0b` (`LPD-90839`, "Noise"), and scenario labels from tests in commit `0c23507d9f513` (`LPD-97393`, `ObjectEntrySitemapURLProviderTest`: "Sitemapable system object definition" and "Inactive object definition"), commit `9240a73b89876` (`LPD-103300`, `ObjectActionDescriptionUpgradeProcessTest`: "Description is blank"), and commit `026929ef5f9af` (`LPD-98049`, `BatchEnginePortletDataHandlerTest`: "Import when the account exists"), and narrating comments in commit `0b6cba965ffc0` (`LPD-110653`, "Let the code speak"). He kept a comment in commit `1d62cab2bfea8` (`LPD-103632`, `ObjectActionAttachmentDownloadTest`) because it tells why the test clears a thread local by hand, and comments in production code in commits `9193663b777e1` (`LPD-103119`) and `9f821bd274a30` (`LPD-111408`) because they tell about a transaction boundary and the behavior of the JAX-RS whiteboard, which the code cannot show.

```diff
 @Test
 public void testGetFoo() throws Exception {
-
-	// Active foo
-
 	Foo foo = _addFoo(true);

 	Assert.assertEquals(foo, _fooLocalService.getFoo(foo.getFooId()));

-	// Inactive foo
-
 	foo = _addFoo(false);

 	Assert.assertNull(_fooLocalService.fetchActiveFoo(foo.getFooId()));
 }
```